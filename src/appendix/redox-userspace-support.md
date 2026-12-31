# Redox 用户态测试与内核切换
r[redox.user.overview]

## KMiri 如何在用户态和内核态之间交接执行
r[redox.user.handoff]

在 Redox 上测试一次控制台写入，首先要决定**谁发起系统调用，又由谁检查返回值**。KMiri 可以按脚本向内核重放请求，也可以解释 Rust 用户程序，让程序在每次调用返回后决定下一步。两种方式都启动 Redox 内核，执行同一套系统调用分派、地址检查和文件操作。

| 要验证的问题 | 用户态输入 | 在 Redox 目录运行 | 谁检查结果 |
| --- | --- | --- | --- |
| 给定描述符、地址和长度，内核能否正确处理写入？ | [预先写好的系统调用和内存操作](#r-redox.user.script) | `./kmiri.sh user` | KMiri 对照脚本检查返回值和内存，启动脚本核对输出 |
| 写入后关闭文件，再写一次，用户程序能否处理错误？ | [可暂停和恢复的 Rust 程序](#r-redox.user.write) | `./kmiri.sh program relibc/unistd/write` | 用户程序断言结果。选择原始 relibc 路径时，还检查 C 接口和 `errno` |

### 两种方式共用的内核入口
r[redox.user.entry]

[`Redox/kmiri.sh`][run] 在一页引导数据的开头写入 `Redox`，在偏移 `0x1a` 处写入入口地址 `0x1040`。
内核的 `startup::kmain` 初始化上下文和全局 scheme（为文件描述符提供操作的服务）。
`userspace_init` 调用 `usermode_bootstrap` 映射引导页，装入能力表并将元数据页设为只读。入口地址标识用户程序的起点，KMiri 无需从那里取出机器指令。

调度器选中用户任务后，[`Redox/src/startup/memory/kmiri/user.rs`][enter] 的 `enter` 从任务的寄存器现场取出程序计数器和栈指针。下面是它处理普通系统调用的核心循环，省略了缺页和退出分支。

```rust,ignore
loop {
    kern_miri_user_step(id, &mut position, &mut entry);
    (*stack).set_instr_pointer(position.pc);
    (*stack).set_stack_pointer(position.sp);
    // 这里只展示 entry.kind == 0 的分支。
    position.values[0] = crate::arch::dispatch_user_call(stack, entry.words);
}
```

1. **进入用户态。** 内核带着任务 ID 和当前位置调用 `kern_miri_user_step`。脚本方式由 [`kmiri/src/shims/kmiri_user.rs`][steps] 推进步骤。程序方式由 [`kmiri/src/shims/kmiri_user_flow.rs`][flow] 在独立解释器栈上运行用户 MIR。
2. **回到内核。** 用户态请求系统调用时，`user_step` 返回。`entry.words` 带回调用号和六个参数。Redox 的 `dispatch_user_call` 将它们写入目标架构的寄存器现场，再交给内核原有的分派函数。若收到的是缺页事件，内核转入 `page_fault_handler`。
3. **交还结果。** 内核把返回值放进 `position.values[0]`。下次推进同一任务时，KMiri 用它核对上一条脚本的 `expect`，或让暂停中的 Rust 函数从原调用点继续运行。阻塞期间，Redox 可以先调度其他任务。

这里的用户态和内核态描述同一个 KMiri 实例中的执行上下文。Redox 负责调度、页表和权限，KMiri 负责保存和恢复解释器状态。当前入口不装载任意 ELF，也不直接执行上游 C 二进制。工具链准备见[Redox 适配总表](redox.md)。下文命令均在 `Redox` 目录执行。

## 从用户态进入内核时，哪些状态跟着切换
r[redox.user.switch]

跟踪一次系统调用时，可以依次问三个问题。**谁在执行代码？调度器选中了哪个任务？当前 CPU 用哪张页表翻译地址？** 这三个答案可以分别变化。以解释 Rust 用户程序为例，假设任务 A 正在 CPU 0 上运行。

| 发生的事情 | CPU 0 上的执行流 | Redox 当前任务 | 当前用户页表 |
| --- | --- | --- | --- |
| A 在用户态准备参数 | A 的 Rust 用户函数 | A | A 的页表 |
| A 发起系统调用 | A 的内核调用栈 | A | 仍用 A 的页表 |
| A 阻塞，调度器选中独立地址空间中的 B | 恢复 B 的内核调用栈 | B | 安装 B 的页表 |
| B 返回用户态 | B 的 Rust 用户函数 | B | 仍用 B 的页表 |
| A 被唤醒并再次获调度 | 先接着处理 A 的系统调用，再恢复 A 的用户函数 | A | 恢复 A 的页表 |

如果调用可以立即完成，第二行之后就能回到 A 的用户函数。若两个任务共享地址空间，调度器仍要换任务，但可以沿用当前页表。下面分别看这两种切换由谁完成。

### 一次控制台写入如何暂停和恢复用户函数
r[redox.user.switch.flow]

运行 `REDOX_LIBC_MODE=original ./kmiri.sh program relibc/unistd/write`，跟踪原始 relibc 路径中[写入 13 字节的调用](#r-redox.user.write.dispatch)。这里有两处需要记住的返回位置。一处在内核的 `enter` 循环中，另一处在用户程序调用 `syscall` 的地方。

1. **内核让出 CPU。** [Redox 入口][enter]用任务的 `debug_id` 标识上下文，从 `InterruptStack` 取出 PC 和 SP。KMiri [按当前 CPU 记录][flow-switch]等待返回的内核解释器线程、用户执行流以及写回位置和事件的两个指针，设置该 CPU 的用户态标记，转到用户执行流的私有栈。内核调用栈停在 `kern_miri_user_step`。
2. **用户函数停在系统调用处。** KMiri 保留 Rust 调用帧和局部变量，为暂停点分配一个标签，用它编码返回的 PC。这个 PC 供内核识别恢复位置，实际的 MIR 调用帧仍由解释器保存。KMiri 写出事件，清除当前 CPU 的用户态标记，暂停用户执行流，恢复刚才等待的内核线程。启用数据竞争检测时，两个方向的交接都会调用 `hand_over_cpu`，让检测器知道同一 CPU 上前后两段执行的顺序。
3. **内核处理请求。** `enter` 将 PC 和 SP 写回寄存器现场。[x86_64 分派入口][x86]把 `SYS_WRITE` 放进 RAX，把 fd 1、地址 `0x1700`、长度 13 分别放进 RDI、RSI、RDX。内核仍以 A 的身份查找 fd 1，读取 A 的缓冲区。
4. **用户函数收到结果。** 内核把 13 写进 `position.values[0]`，再次调用 `kern_miri_user_step`。KMiri 根据上下文和恢复位置找到暂停的用户执行流，让原先的调用返回 13。调用者可以接着关闭文件，无需从入口 `0x1040` 重跑程序。再次写入时，内核返回 `-9`。恢复后的 relibc 把它转换为 `-1`，并将 `EBADF` 写入该用户执行流的线程局部变量 `errno`。

[脚本重放](#r-redox.user.script)也经过同一套寄存器分派。此时 KMiri 只需记住脚本执行到哪一步、上次调用应返回什么，没有一组等着恢复的 Rust 用户调用帧。

### 请求阻塞时，谁来切换任务和页表
r[redox.user.switch.address]

运行 [`./kmiri.sh program scheme/ipc`](#r-redox.user.service.ipc)。[客户端和服务端][ipc]都把 `BUF` 定义为 `0x1500`。跟踪一次打开文件的请求，就能看到为什么必须结合当前任务解释这个地址。

1. 客户端 A 在自己的 `0x1500` 写入四个字节 `note`，用根描述符 2 发起 `SYS_OPENAT_INTO2`。进入内核后，A 的用户函数已经暂停。等待服务端应答时，A 的内核调用也会阻塞。
2. Redox 选中服务端 B。[调度适配层][task-switch]通过 `kern_miri_context_switch` 恢复目标内核上下文，再执行 `switch_finish_hook`。这一步恢复的是 B 在内核中的执行位置。等 B 的系统调用返回，才轮到 B 的用户函数继续。
3. [每个 CPU 的切换钩子][address-switch]比较前后两个地址空间。若指向同一个对象就直接返回。这里 A 和 B 各有一张页表，CPU 要从 A 的 `used_by` 集合退出，处理待确认的 TLB 刷新，再加入 B 的集合，更新 `current_addrsp` 并调用 `make_current`。若目标是没有用户地址空间的空闲上下文，则安装空用户页表。
4. [服务端 B][ipc-fixture] 通过 fd 1 上的 `SYS_READ` 把 64 字节请求包读到自己的 `0x1500`。它从包内的 `args[1]` 取得路径的访问地址，读出 `note`，再用自己的 `0x1500` 发回 16 字节应答。A 和 B 的缓冲区地址数值相同，内容各自独立。
5. 应答使 A 可以继续执行。调度器再次选中 A 时，恢复 A 的内核现场和地址空间。打开操作完成后，A 的用户函数才从 `syscall` 收到 fd 3。唤醒只意味着任务可以运行，具体何时运行由调度器决定。

在 x86_64 上，[RMM 的 KMiri 实现][table-switch]用 `root()` 和 `install()` 读取和安装模拟页表根，代替读写硬件 CR3。单页和全量地址翻译缓存失效分别交给 `flush()` 和 `flush_all()`。Redox 仍决定何时更换页表、何时让旧翻译失效。

**页表管到哪些内存？** [用户执行流的私有栈和 Rust 堆][flow]由 KMiri 保存，未映射进 Redox 用户页表。访问用户映射时，`kern_miri_u_load`、`kern_miri_u_store` 和 `kern_miri_u_cas` 才会按用户权限查页表。例如[控制台缓冲区](#r-redox.user.write.buffer)先从 Rust 切片复制到用户地址 `0x1700`，内核拿到的是这个用户地址。普通 Rust 局部变量的读写不能用来验证 Redox 的页表保护。

### 缺页和中断如何改变返回路径
r[redox.user.switch.events]

系统调用、缺页和中断都可能让用户执行流暂停。[KMiri 写回事件时][flow-event]会区分恢复位置。系统调用的 PC 指向调用之后，缺页保留出错的访问位置。否则内核即使补好了映射，用户程序也会跳过那次读写。

- **用户访问缺页。** Redox 的 `enter` 从事件中取出故障地址、是否写入和页面是否存在，标明访问来自用户态，交给 `page_fault_handler`。当前入口要求处理成功，再次进入用户态时可以重试。另一个容易混淆的例子是[控制台测试](#r-redox.user.program.lifecycle)把无效地址传给时钟系统调用。此时是内核向用户缓冲区复制结果失败，用户函数收到 `EFAULT`。
- **用户执行前已有中断待处理。** KMiri [要求内核在关中断状态下交接][flow-irq]，并在[恢复用户函数前检查当前 CPU 的待处理中断][flow-switch]。若有中断，KMiri 可以先返回中断事件，用户函数还没执行下一步。这里的 [Redox 用户入口][enter]只接收系统调用和缺页，其他事件会触发 `unsupported user event`。下面的双核测试走独立的内核中断入口，不能据此推断用户态定时抢占已经跑通。

### 两个 CPU 如何协调唤醒和页表刷新
r[redox.user.switch.smp]

用户执行流可以暂停，CPU 仍有自己的当前任务、页表根和中断状态。CPU 0 更换页表不会自动改变 CPU 1 的页表。若另一颗 CPU 还缓存着旧的地址翻译，内核需要通知它刷新，并确认它已经处理请求。这种跨核刷新称为 TLB shootdown。

运行 `./kmiri.sh smp`，对照[双核测试中的断言][smp-switch]观察三个阶段。

| 日志 | CPU 0 做什么 | CPU 1 做什么 |
| --- | --- | --- |
| `Redox SMP handshake OK` | 注册核间中断（IPI）入口，给第二颗 CPU 准备启动栈和空闲栈，等待它上线 | 安装空用户页表，进入空闲上下文，登记自己并通知 CPU 0 |
| `Redox remote wake OK` | 创建工作任务，将它限定在 CPU 1 上并远程唤醒，检查本核仍使用空用户页表 | 处理中断和唤醒队列，调度工作任务，检查本核已安装非空用户页表 |
| `Redox TLB ack OK` | 记录地址空间的 `tlb_ack`，向 CPU 1 发出刷新请求，最终检查计数恰好增加 1 | 处理刷新请求，检查待刷新标志已清除，阻塞工作任务，回到空闲上下文并检查空用户页表已恢复 |

KMiri 可能把多个 IPI 合并成一次通知。因此 CPU 1 每次进入中断处理函数都会检查 TLB 刷新请求和任务唤醒队列，不能靠中断次数判断完成了多少项工作。这个测试验证的是内核工作任务的远程唤醒和刷新确认。`scheme/ipc` 验证两个用户任务之间的请求和应答。两者都没有验证一个正在运行的 Rust 用户函数从 CPU 0 迁移到 CPU 1 后继续执行。

## 要让 KMiri 解释一个新测例，需要改哪些代码
r[redox.user.port]

先判断想检查哪一段代码。如果只关心内核收到参数后怎样处理，通常改脚本就够了。如果要检查用户函数怎样构造参数、怎样处理短写或错误，就要让 KMiri 执行这段 Rust 代码。这里的“原生解释”指直接解释编入测试程序的 Rust MIR。上游 C 测试仍需要 Rust 入口来表达相同的操作和断言。

| 改动位置 | 重放系统调用（`user`） | 解释 Rust 用户程序（`program`） |
| --- | --- | --- |
| 测例输入 | 在 [`kmiri-user.toml`][script] 写入内存操作、调用号、参数和预期结果 | 在 [`console.rs`][console] 的 `main` 选择场景，执行 Rust 函数 |
| 用户缓冲区 | 用 `write` 预置字节，用 `check` 核对内存 | 用 [`UPtr`][user] 在用户映射中读写，或复用 relibc 的传输代码 |
| 系统调用 | `nr` 和 `args` 直接描述内核收到的请求 | 用 `kmiri_user::syscall` 发起请求，或调用原始 relibc 入口 |
| 结果判定 | 每一步的 `expect` 检查固定返回值，启动脚本检查输出 | Rust 代码按实际返回值分支并断言。运行器还可核对标准输出、调用路径和退出次数 |
| 新增测例时的内核改动 | 已支持的调用沿用原分派器 | 同样复用原分派器。只有需要新的入口事件或任务初始化方式时，才需要检查内核适配层 |

### 原测试的哪些行还能执行
r[redox.user.port.source]

**直接解释 Rust MIR 仍可能需要改测试源码。** 先区分两件事。上游文件可以保持不动，但如果运行的是另写的 TOML 或 Rust 翻译入口，就没有执行那个上游文件。要判断保留了什么，应当从实际登记的入口往下看，直到进入内核。

假设已有一个 Rust 测试，环境已经打开 fd 1。下面的 `write` 和 `close` 表示原测试依赖的封装，失败时返回正的错误号。这是为了对照改动而写的示例，仓库中的上游 C 测例见[下文](#r-redox.user.port.upstream)。

```rust,ignore
fn test_write() {
    let msg = b"Hello";
    assert_eq!(write(1, msg).unwrap(), 5);
    close(1).unwrap();
    assert_eq!(write(1, msg).unwrap_err(), EBADF);
}
```

**方式一，重放请求。** 把上面四行改写为以下步骤。假设用户页可写，且 fd 1 已在前序步骤打开。这段示意没有包含引导和退出步骤，不能直接替换仓库中的完整脚本。

```toml
[[user.step]]
write = "0x1200"
data = "Hello"

[[user.step]]
nr = 0x21000004
args = ["1", "0x1200", "5"]
expect = "5"

[[user.step]]
nr = 0x20000006
args = ["1"]
expect = "0"

[[user.step]]
nr = 0x21000004
args = ["1", "0x1200", "5"]
expect = "-9"
```

这里的 `write = "0x1200"` 只准备内存。两个 `nr = 0x21000004` 才请求写入。原函数里的局部变量、`unwrap_err()` 和错误转换都不会执行。即使上游后来改成遇到短写就循环重试，这份脚本仍只会检查固定序列，需要人工同步改动。

**方式二，解释 Rust 函数。** 可以把依赖替换放在测试函数中，也可以集中放进库。两种接法都保留 Rust 的执行顺序，区别在于用户态的哪一层负责把参数交给内核。

| 原测试的操作 | Rust 直接调用系统调用 | Rust 调用已适配的 relibc |
| --- | --- | --- |
| `let msg = b"Hello"` | 保留。另用 `UPtr` 将 5 字节存到用户映射 | 保留。把指针和长度传给 `unistd::write`，由库内传输层复制 |
| 第一次 `write` | 传 fd、用户地址和长度给 `syscall`，检查结果为 5 | 调用 C ABI 入口，检查返回值为 5 |
| `close(1)` | 发出 `SYS_CLOSE`，检查返回 0 | 可以调用已接入的库函数。当前 [`write` 测例][original]仍直接发出 `SYS_CLOSE` |
| 再次写入并取出错误 | 原始系统调用返回 `-9`。使用 `Error::demux` 包装后可检查正的 `EBADF` | 检查函数返回 `-1`，再单独读取当前用户线程的 `errno` 并检查 `EBADF` |

如果提供与原测试同签名、同错误语义的 Rust 封装，上面 `test_write` 的函数体就可以原样复用，改动集中在封装和入口注册。若直接把 `write` 换成 C ABI 函数，就必须一起改参数和断言。只把期望值从 `-9` 改成 `-1` 会漏掉对具体错误的检查。

### 仓库中的 write 测试保留了什么
r[redox.user.port.upstream]

上游 [`tests/unistd/write.c`][write-c] 的测试主体只有一次写入和一次失败检查。

```c
int main(void) {
    int written = write(STDOUT_FILENO, "Hello World!\n", 13);
    ERROR_IF(write, written, == -1);
}
```

两条 Rust 路径都把 C 的 `main` 换成注册过的 Rust 函数，保留 fd 1、13 个输入字节和[上游期望输出][expected]。测试环境从 debug 根能力打开 fd 1。检查写满 13 字节比上游的失败检查更严格，关闭后重试是额外的错误路径。

- [系统调用对照版本][console]保留 Rust 的切片、循环和断言，通过 `calls::write` 复用描述符转换，再由闭包把数据写到 `0x1200`。它没有调用 `unistd::write`。
- [原始库版本][original]把 Rust 字节串传给 `unistd::write`。用户测试看不到传输层选择的 `0x1700`，仍需用 `with_runtime` 建立运行环境。这里的 `original` 指实际调用的 relibc 实现。上游 C 的 `main` 和 `ERROR_IF` 宏都没有被执行。
- [仓库的 TOML 脚本](#r-redox.user.script.console)用 fd 3 写入 17 字节。它验证控制台系统调用，不能计为这份上游测试通过。

这一区别会改变能发现的问题。[文件截断测例](#r-redox.user.truncate)在用户库里把元数据借用为 `&[u64]` 时触发了对齐诊断。重放已经准备好的参数时，KMiri 看不到那次借用。直接调用系统调用的 Rust 版本也只检查它实际执行的参数构造代码。

### 用户态适配的五个阶段
r[redox.user.port.reuse]

**目标是让越来越多的上游测试保留原来的写法。** 前三个阶段已经有运行实例。第四阶段仍需接入 Rust 标准库的 Redox 后端，第五阶段是长期目标。下表以写文件为例，说明每一步把哪些工作从测试中移到公共运行环境。

| 阶段 | 原测试需要怎么改 | 当前进展 |
| --- | --- | --- |
| 1．重写测试为 TOML | 手工列出准备缓冲区、打开、写入和关闭的步骤，把断言改为固定的预期结果。上游函数不执行。 | 已支持[脚本重放](#r-redox.user.script)。适合单独检查内核接收的参数和返回值。 |
| 2．保留 Rust 测试逻辑，适配 syscall | 保留循环、分支和断言，用 `UPtr` 传递缓冲区，用 `kmiri_user::syscall` 替换依赖操作系统的调用。若封装保留原签名和错误语义，测试函数体可以复用。 | [直接调用路径](#r-redox.user.port.example)已支持部分场景。上游是 C 时仍需编写 Rust 入口。 |
| 3．保留 Rust 测试逻辑，适配 relibc | 测试调用 `unistd::write` 等库入口，公共传输层负责复制缓冲区。测试按库接口检查返回值和 `errno`。 | [原始 relibc 路径](#r-redox.user.program.modes)已覆盖部分接口。[文件截断测例](#r-redox.user.truncate)说明保留库内参数转换能发现什么问题。 |
| 4．适配 Rust 标准库和用户运行时 | 让测试保留 `std::fs::write` 等调用。由公共运行时初始化进程状态，由标准库后端把文件操作交给 Redox。此时仍可能需要专门的测试入口。 | 尚未完整实现。现有线程局部状态、私有堆和 relibc 初始化只覆盖已接入的路径。 |
| 5．原始 Rust 测试源码零修改运行 | 直接选择上游测试并执行原入口、辅助函数和断言。运行器从外部提供构建配置、参数、文件和所需服务。 | 长期目标。需要证明执行了原始测试，不能仅凭上游文件没有改动就判定通过。 |

第四、第五阶段可以用同一份测试区分。若仍要另写一个注册函数来调用 `std::fs::write`，只能证明这条标准库路径可以执行。若运行器能直接选择上游测试，原来的初始化、写入、读回和错误断言都实际运行，才有证据说明这份测试达到了第五阶段。

这五个阶段描述减少源码改动的方向。已有后端能满足需求时，可以直接复用，无需为每个测试依次实现五个版本。各阶段的[技术依赖与验收标准](redox-roadmap.md#r-redox.roadmap.userspace)和[上游测试等价性分级](redox-tests.md#r-redox.tests.levels)分别记录。Rust 测试零修改运行也不能计作上游 C 原件通过。

### 阶段 2 和阶段 3 的区别：谁负责适配 KMiri
r[redox.user.port.layers]

两个阶段都解释 Rust 用户程序，也都把系统调用交给 Redox 内核。最容易看出差别的地方是**谁负责把 Rust 切片变成内核能读的用户缓冲区**。以 [`relibc/unistd/write`](#r-redox.user.write) 为例，两条路径都向 fd 1 写入 13 字节。

```text
阶段 2  Rust 测试 → 测试辅助函数 write → calls::write
                   → 测试提供的闭包用 UPtr 复制到 0x1200 → SYS_WRITE

阶段 3  Rust 测试 → relibc 的 unistd::write → Sys::write → calls::write
                   → redox_rt::sys::posix_write
                   → 公共传输层用 UPtr 复制到 0x1700 → SYS_WRITE
```

| 对比项 | 阶段 2：在测试侧适配 | 阶段 3：在系统库边界适配 |
| --- | --- | --- |
| 主要改动 | [测试或辅助函数][console]选择用户地址、复制数据、组织系统调用参数并处理内核错误码。 | [构建适配脚本][setup]接入运行时和[公共传输层][transport]，测试通过原始库接口传入指针和长度。 |
| 对测试源码的影响 | 测试直接使用 `UPtr` 和 `syscall` 时，原来一次函数调用可能要展开成复制循环、调用和错误转换。可将这些操作收进同签名的辅助函数。 | 测试无需知道缓冲区放在 `0x1700`。若原测试使用 Rust 的 `Result` 接口，改用 C ABI 时仍要调整参数和错误断言。 |
| 新增测试的成本 | 另一个写入测试可以复用已有辅助函数。遇到新的参数布局或读回操作时，测试侧还要处理相应的内存复制。 | 首次接入库需要准备线程状态、描述符和传输代码。后续使用同一接口的测例可以共享这些工作，新增库接口仍要核对底层支持。 |
| 可检查的 UB | KMiri 检查实际执行的测试、辅助函数、复用的库代码和内核路径。这里执行了 `calls::write`，跳过了 `unistd::write` 中从裸指针构造切片的操作。 | 还可检查实际经过的原始库函数，包括切片构造、平台参数转换和错误处理。未执行的库分支仍不在覆盖范围内。 |

**判断阶段要沿着被测操作查看调用链。** 把阶段 2 的代码集中到一个共享辅助函数，也能让多个测试少改几行。只要它仍绕过被测库入口，就不能据此认定验证了原始 relibc。反过来，[阶段 3 的写入测试][original]通过 `unistd::write` 验证了库的写入路径，但中间直接调用 `SYS_CLOSE`，因此没有验证 relibc 的 `close`。

选择适配位置时，应尽量保留希望检查的库代码。例如[文件截断测试](#r-redox.user.truncate)让原始库先构造文件操作元数据，再由传输层发出请求。若为了复用而在公共辅助函数里直接拼好三个整数，所有调用它的测试都会绕过曾触发对齐 UB 的切片构造。

### 第一次接入 Rust 用户程序时增加了什么
r[redox.user.port.infrastructure]

两个模式都由 [`kmiri.sh`][run] 创建引导页并启动内核。脚本模式把 TOML 步骤追加到机器配置。程序模式要让解释器找到可执行的 Rust 函数，还要让该函数在请求内核服务时能够暂停。Redox 端口已经完成以下工作，普通测例可以直接复用。

1. **把用户函数编入本次构建。** 启动脚本设置 `KMIRI_PROGRAM` 和 `REDOX_KMIRI_CASE`，在临时 Cargo 清单里加入 [`redox-console`][program-manifest] 和 `kmiri-user`。前者是以 `console.rs` 为入口的 `#![no_std]` 库。[内核构建脚本][program-build]检测到 `KMIRI_PROGRAM` 后启用 `cfg(kmiri_program)`。独立内核的常规清单无需依赖聚合仓库中的测试程序。
2. **登记用户入口。** [`user::register`][enter] 调用 `kmiri_user::start(redox_console::main)`。需要配对任务时，它还用 `executable` 把客户端函数登记到另一个入口地址。调度器选中任务后，仍从同一个 [`enter` 循环](#r-redox.user.entry)出发。
3. **把用户操作交给解释器。** [`kmiri-user` 的公共接口][user]把系统调用参数补齐到六个字。[KMiri 后端][program-backend]通过 `kern_miri_u_call` 暂停用户函数，通过 `kern_miri_u_load` 和 `kern_miri_u_store` 访问用户映射。内核处理完调用后，用户函数从原调用点取得返回值。测试代码无需自行保存寄存器或切换页表。

### 把控制台脚本的 17 字节写入改成 Rust
r[redox.user.port.example]

以下对照保持 fd、地址和内容相同。假设前一步已在当前任务打开 fd 3。脚本中的两步先准备内存，再请求写入。完整的打开和关闭步骤见[控制台重放测例](#r-redox.user.script.console)。

```toml
[[user.step]]
write = "0x1200"
data = "Redox console OK\n"
[[user.step]]
nr = 0x21000004 # write
args = ["3", "0x1200", "17"]
expect = "17"
```

在 Rust 中可以把这两步写成下面的函数。这个示例只演示转换，仓库中[实际的 Rust 测例](#r-redox.user.write)使用 fd 1 和 13 字节消息。

```rust,ignore
use kmiri_user::{UPtr, syscall};
use syscall::SYS_WRITE;

fn send_console(fd: usize) {
    let bytes = b"Redox console OK\n";
    let buf = UPtr::<u8>::new(0x1200);
    for (i, &byte) in bytes.iter().enumerate() {
        buf.at(i).store(byte);
    }
    let written = syscall(SYS_WRITE, &[fd, 0x1200, bytes.len()]);
    assert_eq!(written, bytes.len() as isize);
}
```

调用 `send_console(3)` 时，循环对应 TOML 的 `write`，`syscall` 对应 `nr` 和 `args`，断言对应 `expect`。如果前一步返回了实际分配的 fd，就可以检查返回值后把它传给函数。若要测试短写，也可以根据 `written` 调整下一次的起始地址和长度。这些计算和分支都会被解释。

这里不能把 `bytes.as_ptr() as usize` 直接填入 `SYS_WRITE`。字节串在解释器管理的 Rust 存储中，内核按当前任务的页表解释地址。示例用 `UPtr` 把字节写到已映射的 `0x1200`。反方向可参考 [`transport::read`][transport-read]，先限制本次请求长度，检查内核返回的字节数，再用 `load` 只取回实际读到的部分。

### 新增 Rust 场景和接入原始 relibc 的区别
r[redox.user.port.library]

对于能复用现有引导页和描述符准备逻辑的单任务场景，按以下顺序接入。

1. 在 [`kmiri.sh`][run] 的 `program` 允许列表加入测试 ID，在 [`console.rs`][console] 的 `main` 为同一 ID 添加匹配分支。这里用 `option_env!` 在编译时读取 ID。让场景函数完成断言后返回，公共入口会发出 `0xffff` 结束任务。新增客户端时还要同步检查客户端数量和退出次数。
2. 先用 `./kmiri.sh program <测试 ID>` 跑通直接调用。需要纳入[单项运行器][runner]时，再登记上游文件、输入和预期结果。运行器的 `--libc syscall` 仍然执行 Rust 程序，和 `./kmiri.sh user` 的 TOML 重放是两条不同路径。
3. 如果还要验证原始 relibc，在 [`original.rs`][original] 用 `with_runtime` 建立库运行环境，调用真实的 Rust 库函数。在场景分支用 `feature = "original"` 选择该实现，并在运行器登记需要观察到的库入口。以 `write` 为例，直接调用检查负错误码，原始库版本还检查关闭 fd 后返回 `-1` 且 `errno == EBADF`。
4. 核对 [`prepare.py`][setup] 和 [`transport.rs`][transport] 是否已支持所需的系统调用。前者在临时构建副本中接入 KMiri 后端，后者负责在 Rust 缓冲区与用户映射之间搬运数据。已有封装可以复用。新增指针参数时，要逐一处理输入长度、输出范围和错误返回，保留库本身的参数构造逻辑。正是保留了这一步，[文件截断测例](#r-redox.user.truncate)才在进入内核前发现了未对齐引用。

## 把操作简化为系统调用并重放
r[redox.user.script]

### 测例：向控制台写入 17 字节
r[redox.user.script.console]

执行 `./kmiri.sh user`。启动脚本把 [`Redox/kmiri-user.toml`][script] 合入临时机器描述。下面是 12 步脚本中连续的第 5～8 步，编号从 0 开始。它把“打开控制台、写一行、关闭”拆成三次系统调用和一次用户内存写入。

```toml
[[user.step]]
nr = 0x101003da # openat_into2(debug root, "", O_RDWR, fd 3)
args = ["0x4000000000000001", "0x1000", "0", "0x30000", "3"]
expect = "3"
[[user.step]]
write = "0x1200"
data = "Redox console OK\n"
[[user.step]]
nr = 0x21000004 # write
args = ["3", "0x1200", "17"]
expect = "17"
[[user.step]]
nr = 0x20000006 # close
args = ["3"]
expect = "0"
```

### KMiri 怎样解释这些步骤
r[redox.user.script.steps]

[`kmiri_user_resume`][steps] 根据程序计数器找到当前任务的脚本进度。它可以连续执行内存检查和写入，遇到需要内核处理的调用才交还控制权。因此 12 个脚本步骤并不对应 12 次系统调用。例如，第 6 步准备缓冲区和第 7 步发出写入请求可以在同一次 `user_step` 中完成。

1. 第 5 步请求内核从 debug 根能力打开描述符 3。内核执行 `openat_into2` 后，KMiri 检查返回值是否为 3。这里的 `expect` 只提供判据，内核实际分配描述符。
2. 第 6 步的 `write = "0x1200"` 让 KMiri 按用户权限把字符串放进引导页。这一步只准备数据，控制台还没有输出。
3. 第 7 步的 `nr = 0x21000004` 才发起 `SYS_WRITE`。内核用 fd 3 找到 debug scheme，从当前用户映射的 `0x1200` 读取 17 字节。KMiri 检查返回值 17，启动脚本另行检查控制台输出 `Redox console OK`。
4. 第 8 步调用 `SYS_CLOSE`，下一次进入脚本时检查结果为 0。任一步的返回值与预期不符，解释器会报告失败的步骤。

同一份脚本也能在调用参数只差一个地址时区分成功和失败。第 1、2 步均发出 `clock_gettime(CLOCK_MONOTONIC, buf)`。地址 `0x1100` 在可写页内，`0x2000` 已越过页尾。复制原语把进度和故障信息交给 Redox，内核决定重试还是返回 `EFAULT`。完整判据如下。

| 步骤 | 判据 |
| --- | --- |
| 0–2 | 引导页 0x1000 有预期字节。clock_gettime 写入 0x1100 返回 0，写入未映射的 0x2000 返回 −14 |
| 3–4 | 读取 0x7fffffffc000 的能力计数，x86-64 为 10，AArch64 为 11，尝试写入同一只读页返回 −14 |
| 5–8 | 从 debug 根能力打开 fd 3，用户缓冲区写入 17 字节，控制台实际显示 Redox console OK，关闭返回 0 |
| 9–10 | 将 O_NONBLOCK 打包到长度参数，openat_into2 返回 fd 4，关闭返回 0 |
| 11 | 未定义的调用号 65535 经过分派返回 ENOSYS，验证后关机 |

最后一步使用约定的结束调用号 `0xffff`。Redox 适配层检查分派结果为 `ENOSYS` 后直接关机。在没有 ACPI 表的配置下，ACPI、MADT 和 NUMA 的缺省提示符合预期。成功日志必须包含 `Redox bootstrap OK`、`Redox console OK` 和 `Redox user syscalls OK`。这条路径可以验证内核对给定请求的处理，未执行用户库的参数检查、错误转换或进程退出。

## 解释 Rust 用户程序，在系统调用处切换
r[redox.user.program]

### 用户程序如何启动和退出
r[redox.user.program.lifecycle]

`./kmiri.sh program` 使用临时 Cargo 清单加载 [`user-programs/redox/console.rs`][console] 和 [`kmiri-user`][user]，保持独立内核的构建依赖不变。[`user::register`][enter] 通过 `kmiri_user::start` 注册 Rust 入口。KMiri 为执行流保留调用栈、私有堆和线程局部状态。执行流调用 `kern_miri_u_call` 时，KMiri 保存返回位置和调用帧，直到内核交还结果。

默认的 `console` 程序读取能力表，找到 debug 根能力，打开 fd 1 并写入 13 字节。它还把时钟结果写到未映射页、只读页和横跨页尾的 `0x1ff8`。三次调用均返回 `EFAULT`。程序核对只读页中的能力计数不变，并检查跨页复制在前一页留下了写入的前缀。

程序也以 `65535` 标记结束。分派器返回 `ENOSYS` 后，适配层调用原生 `exit_this_context`。启动 CPU（BSP）回到空闲上下文，检查任务已正常终止、不在运行且已脱离地址空间，移除无父进程的引导任务并检查弱引用失效。再次启动同一程序，确认两次退出后占用帧数相等、唤醒列表为空，最后打印 `Redox program exit OK`。这里由 BSP 观察任务退出，尚未执行用户态父进程的 `wait`。

### Rust 用户程序的执行模式
r[redox.user.program.modes]

单项运行器中的同一个测试 ID 可以走两条路径。两者都启动 Redox 内核，由内核调度 Rust 用户任务。区别在于系统调用之前执行了哪些用户态代码。

| 单项运行器参数 | 用户态调用路径 | 验证范围 |
| --- | --- | --- |
| `--libc syscall`（默认） | Rust 场景直接组织系统调用，部分复用 relibc 参数转换 | 内核分派、用户内存复制、文件或设备行为 |
| `--libc original` | Rust 翻译入口调用 relibc 的 C ABI 函数，经 Redox 平台实现和 redox-rt 发起系统调用 | 在上述路径上增加实际经过的库代码，包括返回值转换和线程局部的 `errno` |

[`Redox/relibc/kmiri/prepare.py`][setup] 在临时构建目录中选择 Redox 平台代码，接入 KMiri 的运行时和系统调用传输层。
[`runtime.rs`][runtime] 为当前用户执行流建立线程控制块（TCB）。文件场景还从内核提供的能力初始化文件描述符表和工作目录。
目前每个测试进程使用一个 Rust 用户执行流。测试不加载上游 C 二进制，也不依赖发行版的动态加载器。
翻译规则和等价性判据见 [Redox 测试适配](redox-tests.md)。

**`--libc syscall` 也会解释用户 MIR。** 这个参数选择用户程序怎样调用内核。`./kmiri.sh user` 才使用上面的固定事件脚本。

### 阶段 3 如何让 KMiri 解释 relibc
r[redox.user.libc.integration]

以 `write` 和 `pipe` 为例，两个测试都从 Rust 翻译入口启动。这里的“原生解释”指 KMiri 能继续解释 relibc 自身的 Rust 函数体，包括 C ABI 入口、Redox 平台实现和错误转换。上游 C 程序仍用来确定输入与判据。运行器没有加载它编译出的 ELF，也没有启动完整的 Redox 用户环境。

#### 从构建副本到第一次库调用
r[redox.user.libc.startup]

1. **选择要解释的实现。** [构建脚本][libc-stage]复制 relibc、generic-rt 和 redox-rt 等源码，在副本中选择 Redox 分支，移除全局 C 符号导出，构建为 Rust 可链接的 `rlib`。这样测试可按模块路径调用 `extern "C"` 函数，保留原参数转换。内核与解释器仍使用自己的目标配置。常规 relibc 构建不经过这些替换。
2. **让库找到当前线程。** [运行时][runtime]的 `with_runtime` 创建线程控制块（TCB），建立自指针，把地址写入当前解释器线程的 `KMIRI_TCB`，启用 TLS 并检查初始 errno。测试体正常返回后，清除激活标志和 TCB 指针。下面的 `write` 示例已有 fd 1，走这条最短路径。
3. **让库找到当前进程的文件。** `pipe` 还需要分配和关闭描述符。[测试入口][pipe-library]先打开 fd 0 至 2，再把当前上下文和文件表的能力句柄交给 `with_files`。它在 `with_runtime` 内安装线程句柄，用 `init_from_fd` 读取真实文件表，设置本次调用的标准输出，返回时释放句柄并清理缓存。传入目录句柄的文件测试还会设置工作目录。子任务需要用自己的句柄重新执行这一步。

#### 如何判断新接口应该改在哪一层
r[redox.user.libc.arguments]

[系统调用适配][libc-abi]复用内核的 syscall 源码，把 x86-64 汇编调用和部分带缓冲区的函数接到 KMiri。先确认参数在 Rust 私有存储中还是已经表示用户虚拟地址，再选择传递方式。

| 调用 | 保留给 relibc 的工作 | 传输层的工作与检查方法 |
| --- | --- | --- |
| `write(fd, buf, len)` | 处理 C 指针、长度和错误返回 | [输入转换][transport]把字节写到用户地址 `0x1700`。本例缓冲区上界为 `0x2000`，超过 2304 字节返回 `E2BIG`，这是当前适配的限制。 |
| `read(fd, buf, len)` | 接收短读长度，调用者决定是否继续读 | [输出转换][transport-read]把请求限制在缓冲区容量内，成功后只复制返回的字节数。管道请求 19 字节，返回 12，20 字节数组尾部的 8 个零必须保留。EOF 时不复制任何字节。 |
| `ftruncate(fd, 100)` | 生成文件操作元数据，构造传给 syscall 层的切片 | [文件请求转换][libc-call]在 `0x1680` 逐项写入最多三个 `u64`，再发出 `SYS_CALL`。若提前在测试中填好这些值，就会跳过[曾触发未对齐引用的代码](#r-redox.user.truncate)。 |
| ACID 的非法地址写入 | 上游直接使用 syscall ABI | 保留整数形式的无效地址，交给内核返回 `EFAULT`。把这个地址当作普通 Rust 缓冲区复制会改变出错位置。 |

因此，给已有 `read` 增加短读判据只需改测试。新增带输出结构体的接口，先在传输层明确字段布局、写回时机和长度。遇到 [`fork`](#r-redox.user.fork) 这种一次调用产生两条执行流的接口，还需要协调解释器、库运行时与内核调度。

### 测例：写入 13 字节，再向已关闭的描述符写入
r[redox.user.write]

上游 [`Redox/relibc/tests/unistd/write.c`][write-c] 把 13 字节写到标准输出，检查调用没有返回 `-1`。Rust 版本额外核对写入长度，并在关闭 fd 1 后重试，以观察错误如何传回用户态。

用同一测试 ID 分别运行两个版本。两次运行使用不同的输出目录，串行执行以避免共享构建目录中的产物互相覆盖。以下命令假设已构建含用户态 TLS 支持的 KMiri。

```sh
export MIRI="$(realpath ../kmiri/target/release/miri)"
out=$(mktemp -d)
python3 redox-os/scripts/kmiri-case.py relibc/unistd/write "$out/direct" --libc syscall
python3 redox-os/scripts/kmiri-case.py relibc/unistd/write "$out/original" --libc original
```

两个版本都使用 `Hello World!\n`，并核对上游 [`tests/expected/unistd/write.stdout`][expected]。对照版本在 [`console.rs`][console] 中把字节放在 `0x1200`，直接检查系统调用错误。原始库版本使用 `0x1700`，还要解释 relibc 如何把内核错误转换成 C 返回值和线程局部的 `errno`。

下面跟踪原始库版本在 x86-64 上的一次成功写入。

```mermaid
sequenceDiagram
    participant U as Rust 用户测试
    participant L as relibc 与 redox-rt
    participant M as KMiri
    participant K as Redox 内核
    participant D as Debug scheme
    K->>M: kern_miri_user_step
    M->>U: 运行用户任务
    rect rgb(225, 239, 255)
        Note over U,L: 用户态
        U->>L: unistd::write(1, buf, 13)
        L->>L: Sys::write → posix_write
        L->>L: 复制 13 字节到用户地址 0x1700
        L->>M: kern_miri_u_call(SYS_WRITE, args, ret)
    end
    M->>M: 暂停用户执行流，保存返回位置
    M-->>K: user_step 返回系统调用事件
    rect rgb(222, 245, 229)
        Note over K,D: 内核态
        K->>K: dispatch_user_call → __inner_syscall_instruction
        K->>K: SYS_WRITE → sys_write，查找 fd 1
        K->>D: kwrite 读取用户缓冲区
        D-->>K: 输出 Hello World! 和换行，返回 13
    end
    K->>M: 写入返回值，再次调用 user_step
    M-->>L: 恢复原用户执行流，返回 13
    L-->>U: write 返回 13，断言通过
```

#### 从用户指针到内核读缓冲区
r[redox.user.write.buffer]

[`user-programs/redox/console.rs`][console] 先检查新任务的 fd 1 尚未打开，再从 debug 根能力打开 fd 1。
[`user-programs/redox/original.rs`][original] 在 `with_runtime` 中执行以下测试主体。

```rust,ignore
let msg = b"Hello World!\n";
let send = || unsafe { unistd::write(1, msg.as_ptr().cast(), msg.len()) };
assert_eq!(send(), 13);
assert_eq!(kmiri_user::syscall(::syscall::SYS_CLOSE, &[1]), 0);
assert_eq!(send(), -1);
assert_eq!(relibc::platform::ERRNO.get(), ::syscall::EBADF);
```

两次 `send()` 都经过 relibc 的 [`header/unistd/mod.rs`][unistd]。它从指针和长度构造切片，调用 Redox 的 [`Sys::write`][pal]，
再经 `calls::write` 和 [`redox_rt::sys::posix_write`][posix] 进入传输层。中间的关闭操作直接发出 `SYS_CLOSE`，本例不验证 libc 的 `close`。

```mermaid
flowchart TB
    A["用户态 MIR 中的字节数组（13 字节）"]
    B["transport.rs 用 UPtr 逐字节写入"]
    C["当前任务的 Redox 用户映射 0x1700 至 0x170c"]
    D["内核构造 UserSlice::ro 并交给 sys_write"]
    E["debug scheme 从用户映射复制数据并输出"]
    A --> B --> C
    B -->|"SYS_WRITE，fd 1，地址 0x1700，长度 13"| D
    D --> E
    C -->|"用户数据"| E
```

内核收到的是映射页中的地址。原始 Rust 指针只在用户侧用于构造切片。
[`Redox/relibc/kmiri/transport.rs`][transport] 为输入保留 `[0x1700, 0x2000)`，超出容量时先返回 `E2BIG`。
因此本例覆盖了库内切片构造、显式复制和内核读取，尚未验证任意用户指针直接跨越系统调用边界的行为。

#### 系统调用怎样交回控制权
r[redox.user.write.dispatch]

| 步骤 | 实现位置 | 本例中的状态变化 |
| --- | --- | --- |
| 暂停用户态 | [`kmiri/src/shims/kmiri_user_flow.rs`][call] | `user_call` 保存待返回的调用，以 `Event::Syscall` 交出调用号和六个参数 |
| 回到内核 | [`Redox/src/startup/memory/kmiri/user.rs`][enter] | `kern_miri_user_step` 返回，内核从 `entry.words` 取参数并调用 `dispatch_user_call` |
| 填写寄存器现场 | [`Redox/src/arch/x86_64/mod.rs`][x86] | RAX 放调用号，RDI、RSI、RDX 分别放 1、0x1700、13，调用 `__inner_syscall_instruction` |
| 处理写入 | [`Redox/src/syscall/mod.rs`][dispatch]、[`syscall/fs.rs`][write]、[`scheme/debug.rs`][debug] | 分派 `SYS_WRITE`，查描述符并调用对应 scheme 的 `kwrite` |
| 恢复用户态 | [`user.rs`][enter] 和 KMiri 用户执行流 | 从 RAX 取回结果，写入 `position.values[0]`，下次 `kern_miri_user_step` 恢复原调用 |

AArch64 的 `dispatch_user_call` 使用 X8 和 X0～X5，调用 [`interrupt::exception::svc`][arm]，从 X0 取回结果。
这两种适配都由解释器交接执行上下文，跳过硬件陷入和异常返回指令。本次日志只验证了 x86-64 路径。

#### 对照日志检查成功与失败
r[redox.user.write.trace]

下面摘录第一轮中打开 fd 1 之后的调用。十进制调用号 553648132 表示 `SYS_WRITE`，536870918 表示 `SYS_CLOSE`。

```text
[kmiri user] flow 0: syscall 553648132(0x1, 0x1700, 0xd, 0x0, 0x0, 0x0)
Hello World!
[kmiri user] flow 0: 553648132 returned 13
[kmiri user] flow 0: syscall 536870918(0x1, 0x0, 0x0, 0x0, 0x0, 0x0)
[kmiri user] flow 0: 536870918 returned 0
[kmiri user] flow 0: syscall 553648132(0x1, 0x1700, 0xd, 0x0, 0x0, 0x0)
[kmiri user] flow 0: 553648132 returned -9
```

第一次写入输出 13 字节，含末尾换行。关闭 fd 1 后，同样的参数得到内核返回值 `-9`。
传输层的 `Error::demux` 将其还原为 `EBADF`，relibc 的 `or_minus_one_errno()` 设置线程局部的 `errno`，向测试返回 `-1`。
两轮任务均正常退出，退出后占用帧数均为 277。
回归判据是两轮计数一致，277 只是本次观测值。

### 测例：为什么 ftruncate 能暴露用户库中的未定义行为
r[redox.user.truncate]

[上游测试][truncate-c]要求先按描述符、再按路径把文件扩展至 100 字节。Rust 翻译入口在 [`original.rs`][file] 中调用 `unistd::ftruncate(fd, 100)`，随后关闭描述符并调用 `unistd::truncate(path, 100)`。

在第一次调用中，relibc 的 Redox 平台实现进入 [`redox_rt::sys::std_fs_call_wo`][std-fs]。它准备把文件操作元数据作为三个 `u64` 传给内核。旧版 [`StdFsCallMeta`][metadata] 只保证 1 字节对齐，构造 `&[u64]` 就触发了 KMiri 的检查。此时内核还没有收到这次截断请求。直接重放已经准备好的系统调用参数会跳过这段转换。

[对齐修复和原始诊断](redox.md#r-redox.ub.fs-meta)记录了这处差异。修复后，请求经内核转发给在线 RedoxFS。客户端重开文件，申请读取 101 字节，确认收到 100 个零字节、第 101 个字节的哨兵不变，再次读取返回 EOF。对只读描述符调用 `ftruncate` 时还会检查 `-1` 和 `EBADF`。

### 阶段 3 在现有测例中覆盖了哪些库代码
r[redox.user.library.coverage]

[单项运行器][runner] 为 10 个 ID 提供 `--libc original`。其中 9 个测试调用 relibc，ACID 保留上游的原始 syscall 接口。选择 `original` 并不自动取得 [L1 等价等级](redox-tests.md#r-redox.tests.levels)。以下按 ID 统计，重复运行和系统调用对照版本不另计。

| 测试 | 库入口与核对内容 | 等级 |
| --- | --- | --- |
| `relibc/unistd/write`、`relibc/fcntl/create` | 检查写入长度、上游输出，以及原始库的错误转换或文件读回 | L1 |
| `relibc/time/gettimeofday`、`os-test/basic/time/clock_gettime` | 分别检查实时时钟的微秒和单调时钟的纳秒。后者还要求 `time::clock_gettime` 和 `redox::clock_gettime` 均命中，时钟 ID 为 4，内核在同一执行流返回 0 | L1 |
| `relibc/unistd/fsync`、`relibc/unistd/ftruncate` | 经在线 RedoxFS 同步或改变文件长度，重开检查数据和 EOF | L1 |
| `relibc/unistd/dup` | [文件客户端][file]用 `dup` 自动分配 fd 5，核对共享偏移和上游输出。用 `dup2` 替换已打开的 fd 1，刷新 `printf` 输出后重开文件读回 `hello fd 4` | L1 |
| `relibc/sys_mman/mmap` | [映射测试][mapping]调用原始 `getpagesize`、`mmap`、`madvise`、`rand` 和 `munmap`，核对页大小和八行进度输出，解除中间页后检查两个相邻页 | L1 |
| `relibc/unistd/pipe` | [父子任务][pipe-library]调用管道、[单线程 fork](#r-redox.user.fork)、读写、关闭和打印函数，核对父子返回值、消息和 EOF | L1 |
| `acid/efault` | [ACID 原测试][acid-raw]直接用 `syscall3` 传入无效地址。检查 `actual_path = redox_syscall` 和同一执行流返回的 `-14` | raw-abi，单列 |

**为什么要保留原始调用边界？** [时钟与非法地址入口][extra-programs]都由 Rust 执行。时钟测试把有效的 `timespec` 交给 relibc，传输层取回内核写入的秒和纳秒。ACID 则把 `0xdeadbeef` 和 `0xfeedface` 作为整数交给 [Redox syscall 传输层][raw-transport]。若先经过 `unistd::write`，它会在内核检查地址前构造无效的 Rust 切片，改变测试要验证的行为。

**映射测试还暴露了运行环境的差异。** Redox 的 `madvise` 当前只记录尚未实现的提示并返回成功。初次执行时，日志库读取了内核的全局日志过滤器，KMiri 拒绝这次跨域访问。现在[临时构建副本][setup]把该提示交给用户态日志接口，并为每个用户执行流独立保存随机数生成器及其采样状态。测例可以继续执行，也保留了原提示。这项结果不代表内核实现了 `madvise` 的内存策略。

### 管道测试如何从同一个 fork 调用点返回两次
r[redox.user.fork]

[上游 pipe.c][pipe-source] 在创建管道后调用一次 `fork()`。子进程关闭读端，写出 `Hello World!` 并关闭写端。父进程关闭写端，申请读取 19 字节，检查长度、内容并打印。两条分支各自退出，程序没有调用 `wait`。

用 `--libc syscall` 运行时，测试通过内部请求 `0xfffe` 启动预先登记的子程序，给它一份继承的文件表。这个版本也能输出正确的消息，却无法检查 `fork` 的返回路径。换成 `--libc original` 后，[Rust 翻译入口][pipe-library]把子分支写成闭包，只携带描述符编号和用户地址。运行过程如下。

1. **保存调用点。** [运行时][fork-runtime]登记一次性的子分支，再调用 `unistd::fork`。Redox 平台实现进入 `redox_rt::proc::fork_impl`，保存信号掩码。[临时构建副本][fork-build]在原本调用汇编包装函数的位置发出内部请求 `0xfffd`。这两个请求号仅供 KMiri 引导环境使用。
2. **复制内核状态。** [引导代码][fork-kernel]复制描述符表，父子可以独立关闭各自的描述符，底层仍指向同一管道。Redox 用 `AddrSpaceWrapper::try_clone` 建立写时复制映射，给子任务设置父任务保存的程序位置和栈指针，再将子任务加入调度队列。引导环境以子任务的调试编号作为返回给父任务的正 PID。
3. **区分两次返回。** [KMiri][fork-flow]核对恢复位置和返回值。子任务在同一调用点以零恢复时才进入登记的闭包。它重新取得文件表访问句柄，恢复信号掩码和 errno，执行 relibc 的子分支返回逻辑。父执行流收到正 PID，继续执行父分支。两条执行流各有自己的解释器栈。
4. **核对隔离与通信。** 父任务在 fork 前向用户地址 `0x1200` 写入 `0x1234`。子任务读到原值，将其改为 `0x5678` 并读回，再向 fd 4 写入 12 字节。父任务从 fd 3 读到消息，再读得到 EOF，此时标记仍为 `0x1234`。这同时检查了私有页隔离和最后一个写端的关闭。

一次两轮运行中，父执行流 0 和 2 分别收到 PID 3 和 5，子执行流 1 和 3 分别写入管道。每轮回收后均剩 277 帧。[运行器][fork-audit]按轮核对返回 PID 和正常退出的任务号，区分子任务的管道写入和父任务的标准输出，并拒绝出现旧请求 `0xfffe` 的日志。编号可以变化。

L1 只表示保留了这个管道用例的判据。这里由引导代码承担单线程进程创建，未运行用户态进程管理器。显式子分支替代了原生栈复制，运行时只重建所需的线程局部状态。这个结果不能推及任意私有堆对象、已注册的 `pthread_atfork` 回调或多线程程序。

#### 从管道测试代码读懂恢复点
r[redox.user.fork.example]

下面摘自[管道翻译入口][pipe-library]。上游 `if (pid == 0)` 的主体被移入闭包，闭包后的代码只由父任务执行。当前测试仍显式提供子分支，因此不能直接把一个普通 Rust 函数里的 `fork()` 换成同名库调用就期望它返回两次。

```rust,ignore
let marker = UPtr::<u32>::new(0x1200);
marker.store(0x1234);
let pid = relibc::kmiri::fork(table, move |pid| {
    assert_eq!(pid, 0);
    assert_eq!(marker.load(), 0x1234);
    marker.store(0x5678);
    assert_eq!(marker.load(), 0x5678);
    assert_eq!(unistd::close(ends[0]), 0);
    send(ends[1], b"Hello World!");
    assert_eq!(unistd::close(ends[1]), 0);
});
assert!(pid > 0);
assert_eq!(unistd::close(ends[1]), 0);
let mut bytes = [0; 20];
assert_eq!(read(ends[0], &mut bytes[..19]), 12);
assert_eq!(&bytes[..12], b"Hello World!");
assert_eq!(&bytes[12..], &[0; 8]);
assert_eq!(read(ends[0], &mut bytes[..19]), 0);
assert_eq!(marker.load(), 0x1234);
```

父任务调用[库入口][fork-libc]，经[平台层的克隆锁][fork-pal]进入 [`fork_impl`][fork-rt]。临时构建在汇编调用处取走一次性闭包。父任务沿普通调用栈返回，子任务由 [`user_flow_start`][fork-start] 分配或复用独立栈，执行 `kmiri_fork_return(0)` 和闭包。这里复用了库的返回分支，跳过了原生 `fork_inner` 中的进程创建。子任务不会从头执行 `pipe()`，也不会再打开一对管道。

以下摘录同一轮的日志，省略文件表初始化、关闭和打印等调用。可用[复现命令](#r-redox.user.evidence)生成完整日志。

```text
[relibc] unistd::fork
[relibc] redox::fork
[kmiri user] flow 0: syscall 65533(0x0, 0x0, 0x0, 0x0, 0x0, 0x0)
Redox fork child runnable pid=3
[kmiri user] flow 0: 65533 returned 3
[kmiri user] flow 0: syscall 570425347(0x3, 0x1700, 0x13, 0x0, 0x0, 0x0)
[kmiri user] flow 1: starts, a child
[kmiri user] page fault at 0x1500 (write true, present true)
[relibc] fork::child
[kmiri user] flow 1: syscall 553648132(0x4, 0x1700, 0xc, 0x0, 0x0, 0x0)
[kmiri user] flow 1: 553648132 returned 12
[kmiri user] flow 0: 570425347 returned 12
[kmiri user] flow 0: syscall 570425347(0x3, 0x1700, 0x13, 0x0, 0x0, 0x0)
[kmiri user] flow 0: 570425347 returned 0
Redox task 3 exited normally
```

这里有三处容易误读。首先，`flow 1` 是解释器的执行流编号，`3` 才是父任务拿到的子任务号。其次，父任务先发起读，子任务写完后父任务才得到 12，不能把相邻两行当作同一次调用。最后，缺页发生在恢复文件表时写入的 `0x1500`。它和标记 `0x1200` 落在同一个 4 KiB 页内，后续改写标记无需再触发一次缺页。页隔离由父子各自读回的值验证。

#### 如何逐步取消显式子分支
r[redox.user.fork.future]

以下是后续设计与验收目标。当前 `pipe` 只验证了上面的单线程路径。

**完整栈复制。** 先让单线程程序在嵌套函数中直接调用 `unistd::fork()`。Redox 已复制用户页表，但 [KMiri 线程][fork-stack]还保存 MIR 调用帧、栈地址记录和活跃分配。仅复制栈指针或一段字节无法恢复局部变量、返回位置和借用关系。

1. 在用户执行流因 fork 暂停、结果尚未写回时，保存调用者的用户帧、返回目标、局部变量和栈分配记录。内核正在处理请求的帧留在内核。父子各自完成同一个待返回调用，分别写回正 PID 和零。
2. 为子进程建立独立的私有分配视图。保持用户可见地址与别名关系，处理栈、堆和 TLS 中相互引用的指针、来源信息、初始化状态和借用跟踪。显式共享的映射仍指向共享对象。复制失败时撤销半建的子任务和资源，只让父任务收到错误。
3. 用两层函数保存栈变量、指向它的指针和一个堆缓冲区。父子从同一行继续，各自修改并返回上层，再检查私有值互不影响、共享管道仍能通信。子任务退出后父任务继续读取并释放自己的对象。通过这个用例后，才能尝试移除管道测试中的闭包。

**多线程 fork。** 先区分进程共享状态和调用线程状态。当前构建把文件表、工作目录和部分锁放在线程局部存储中，[锁地址转换][fork-locks]也按线程分配槽位。多个线程共享一个进程时，需要让它们看到同一文件表、工作目录、堆和锁地址，分别维护 TCB、errno、信号掩码与调用栈。

在一个确定的调度点取得进程快照。父进程保留全部线程，子进程仅恢复调用线程，给它新的任务身份，不继承其他线程的可运行队列项、等待关系或计时器回调。库内部锁需要逐项规定恢复方法，不能把应用持有的互斥锁一律解锁。按 [fork 的多线程约束](https://man7.org/linux/man-pages/man2/fork.2.html)，子进程在 exec 前只调用异步信号安全的函数。现有重建文件表和 stdio 的路径还需审查分配和加锁行为。

最小测试让线程 A 等待管道，线程 B 发起 fork。子进程只用预先准备的描述符写入一次并退出。父进程的 A 应只被唤醒一次，B 仍能继续。再交换调用者，验证实现没有把主线程写死为唯一能恢复的线程。

**pthread_atfork。** 可以先在单线程路径验证回调顺序，再增加跨线程注册。当前 [`pthread_atfork`][fork-hooks] 将三类回调追加到线程局部链表，[`fork`][fork-libc] 正向遍历准备回调。新建子执行流也不会自动继承父线程的注册表。仅看见 `fork::child` 不能证明任何用户回调已执行。

按 [pthread_atfork 的顺序约定](https://man7.org/linux/man-pages/man3/pthread_atfork.3.html)，将注册表归属进程，在调用时取得稳定快照，释放注册表锁后执行回调。先注册 A，再注册 B，用预先打开的管道写入短标记，分别核对以下顺序。

| 位置 | 期望记录 | 能排除的问题 |
| --- | --- | --- |
| 复制前，调用线程 | `prepare B → prepare A` | 准备回调错误地按注册顺序运行 |
| 成功后，父进程 | `parent A → parent B` | 重复运行、遗漏或进入子分支 |
| 成功后，子进程 | `child A → child B` | 新 TLS 丢失注册表，或父子使用了同一条返回路径 |

只约束各分支内部的顺序，父子谁先得到调度都可以。再让线程 A 注册、线程 B 调用 fork，检查回调在 B 的上下文执行。最后注入创建失败，确认没有子任务或子回调，父端完成清理并保留错误码。这几项应独立记录，不能从管道输出推断通过。

### 复现原始库测试并检查执行证据
r[redox.user.evidence]

沿用上例的 `MIRI` 和 `out`，按需串行运行其他测例。

```sh
python3 redox-os/scripts/kmiri-case.py relibc/fcntl/create "$out/create" --libc original
python3 redox-os/scripts/kmiri-case.py relibc/time/gettimeofday "$out/gettimeofday" --libc original
python3 redox-os/scripts/kmiri-case.py relibc/unistd/ftruncate "$out/ftruncate" --libc original
python3 redox-os/scripts/kmiri-case.py relibc/unistd/fsync "$out/fsync" --libc original
python3 redox-os/scripts/kmiri-case.py relibc/unistd/dup "$out/dup" --libc original
python3 redox-os/scripts/kmiri-case.py relibc/sys_mman/mmap "$out/mmap" --libc original
python3 redox-os/scripts/kmiri-case.py relibc/unistd/pipe "$out/pipe" --libc original
python3 redox-os/scripts/kmiri-case.py os-test/basic/time/clock_gettime "$out/clock" --libc original
python3 redox-os/scripts/kmiri-case.py acid/efault "$out/efault" --libc original
```

查看各目录的 `console.log` 和 `result.json`。以 `write` 的原始库版本为例，按以下顺序核对两轮结果。

| 检查位置 | 应看到的证据 |
| --- | --- |
| `console.log` | 每轮都有 `[relibc] unistd::write` 和 `[relibc] redox::write`，随后出现 `SYS_WRITE` 的调用轨迹 |
| `result.json` 的 `rounds` | 两轮的 `missing` 都为空，`kernel` 和 `output_ok` 都为真。[运行器][runner]从调试写入中提取标准输出，单独与期望文件比对 |
| `result.json` 的 `actual_path` 和 `status` | 分别为 `relibc` 和 `passed`。只有退出标记而缺少库入口时，运行器会拒绝这次结果 |

`write` 走内核 debug scheme。`create` 还要启动独立的 RedoxFS 服务，创建文件、写入、关闭、重开并核对内容和 EOF。
`gettimeofday` 在对齐修复前已通过两轮 L1 检查，每轮经过时间查询、printf 和 Redox 写入入口。
`ftruncate` 验证按描述符和路径扩展到 100 字节、短读、EOF 和只读拒绝。`fsync` 重建上游 example_dir 中的空文件，每轮检查一次同步调用和重新打开后的文件内容。
两轮执行成功只证明这些断言通过。判定与上游测试等价时，还需核对输入、前置条件和断言。

## 文件服务如何参与用户态测试
r[redox.user.service]

### 跨地址空间的 scheme 请求
r[redox.user.service.ipc]

`./kmiri.sh program scheme/ipc` 将[服务和客户端][ipc]放在不同的 Redox 上下文中。服务端取得根描述符后发出 65534，原分派器返回 ENOSYS，测试入口再创建客户端，转交 fd 2，并在独立地址空间映射一页。客户端入口为 0x1050。它没有首进程的全局能力表。每个上下文各自调用 65535 退出。BSP 逐个检查任务状态和弱引用，最后比较两轮占用帧数。

最初给两个任务都运行完整的 usermode_bootstrap，退出时在 src/scheme/mod.rs 触发 `assertion failed: scheme.is_some()`。重复创建的管理能力都指向 ID 0，第二次关闭时该项已经被移除。现在只复用页映射步骤。这个断言来自内核，KMiri 没有报告 UB。

### 内核与 RedoxFS 的分步重放
r[redox.user.service.replay]

这里重放的是内核与文件服务之间的请求和应答。两次内核启动都运行 Rust 用户程序，与方式一由 TOML 提供系统调用的重放处在不同层次。用下面三条命令复现同一个文件场景。前一条成功后再运行下一条，日志保存在新建的临时目录中。

```bash
logs=$(mktemp -d)
./kmiri.sh program scheme/record > "$logs/requests.log" &&
    ./redoxfs/kmiri.sh replay "$logs/requests.log" > "$logs/replies.log" &&
    ./kmiri.sh program scheme/replies "$logs/replies.log" > "$logs/client.log"
```

| 步骤 | 输入与检查 |
| --- | --- |
| 记录 | 引导两个独立的用户上下文。服务端从内核套接字读出 Sqe，在应答前复制路径或写入字节，清零地址字段。两轮共 14 条 SQE 记录。 |
| 文件服务 | 每轮使用新的 RedoxFS 内存盘，以实际分配的句柄重放七条请求。四条应答各含 16 字节 Cqe 和 5 字节输出区。仅 Read 带回数据。两轮结果一致才输出一行 REDOXFS_CQES。 |
| 应答 | 重新引导 Redox。服务端逐项核对路径、打开标志、tag、操作码、长度和偏移，通过套接字写回原始 Cqe。读请求另将五字节输出写入本轮映射。客户端独立检查系统调用结果及读回内容。 |

这是固定负载的离线协议验证。两次内核启动之间只传递数据，不共享地址空间或磁盘。服务端运行时没有挂载 RedoxFS，不能据此判断在线服务的并发处理、进程凭据查询或磁盘驱动行为。

### 在线文件服务
r[redox.user.service.live]

在 Redox 目录运行 `./kmiri.sh program scheme/live`。默认构建相邻 kmiri 仓库的 release 解释器，可用 MIRI 指定已有二进制。临时 Cargo 清单从 RedoxFS 的锁文件开始解析，离线使用本机已缓存的依赖。机器内存为 256 MiB，每个 Rust 执行流使用 8 MiB 私有栈。服务使用 8 MiB DiskMemory 和固定时间。用户缓冲区仍通过 Redox 映射传递。此场景不启动发行版、进程管理器或 FUSE，不支持需要外部凭据服务的请求。

`./kmiri.sh program scheme/live-offsets` 以不同身份启动两名读者，检查权限拒绝与独立偏移。成功时两轮共退出六个任务。这里的读写使用 relibc 平台参数转换和 kmiri-user 地址复制。

### 在线断开
r[redox.user.service.disconnect]

`./kmiri.sh program scheme/live-disconnect` 在收到 OpenAt 后关闭套接字。查看客户端的三次返回值，依次为 −19、−9、−19。只有服务和客户端都正常退出、两轮资源计数一致时，才会显示 `Redox program exit OK`。

### 通过 RedoxFS 运行 relibc 文件测试
r[redox.user.service.files]

以下命令和判据对应默认的 `--libc syscall` 对照路径。原始库路径见[执行模式](#r-redox.user.program.modes)。在 `Redox` 目录串行运行所选用例，每次指定一个尚不存在的结果目录。

```sh
python3 redox-os/scripts/kmiri-case.py relibc/unistd/dup /tmp/redox-dup
python3 redox-os/scripts/kmiri-case.py relibc/fcntl/create /tmp/redox-create
python3 redox-os/scripts/kmiri-case.py relibc/unistd/fsync /tmp/redox-fsync
python3 redox-os/scripts/kmiri-case.py relibc/unistd/ftruncate /tmp/redox-ftruncate
```

其中 `fsync` 和 `ftruncate` 通过 `SYS_CALL` 传入 `STD_FS` 元数据。内核将请求转发给独立地址空间中的 RedoxFS，
服务使用原有的 [`FileScheme`][files] 和[文件资源][resource]实现。每项均检查打开、操作、关闭、重开、读回和 EOF。
单项运行器将服务依赖、构建输入摘要和两轮退出结果写入 `result.json`，系统调用轨迹保存在 `console.log`。

- `dup` 通过 `SYS_DUP_INTO` 将描述符 4 复制到 5。读出 `a` 并关闭 4 后，5 接着读出 `b`。随后将重开的文件复制到空闲的描述符 1，写入 `hello fd 4`，重开验证内容。目标编号由客户端指定，未验证 relibc 自动选取空闲编号、替换已有标准输出或上游 printf 输出。
- `create` 以只写、创建、截断标志和 0755 模式打开 `create.out`，写入上游的 13 字节并关闭。额外以只读方式重开，逐字节核对内容和 EOF。
- `fsync` 在测试卷创建并写入 `sync`，以此替代上游的预置文件。以读写方式重开，同步返回 0，关闭后读回 `redox`。内存盘上的重新打开不能证明断电持久性。
- `ftruncate` 创建 `ftruncate.out`，按描述符扩展到 100 字节。关闭后按路径重新打开并再次设置长度，模拟上游的 `truncate(path, 100)`。请求读取 101 字节时只返回 100 个零字节，末尾哨兵不变。用只读描述符截断返回 EBADF。

[arm]: https://github.com/KMiri-rs/Redox/blob/a91869e2d487528a5b8be21a6845c4d58d9c9cd4/src/arch/aarch64/mod.rs#L105-L117
[call]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/shims/kmiri_user_flow.rs#L853-L881
[console]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f6c5ce2c3cd9573019af15016c75a10eeabe6f3/user-programs/redox/console.rs
[debug]: https://github.com/KMiri-rs/Redox/blob/a91869e2d487528a5b8be21a6845c4d58d9c9cd4/src/scheme/debug.rs#L169-L188
[dispatch]: https://github.com/KMiri-rs/Redox/blob/a91869e2d487528a5b8be21a6845c4d58d9c9cd4/src/syscall/mod.rs
[enter]: https://github.com/KMiri-rs/Redox/blob/a98d43ba3f39a7607cad38b1f34664ba38b4aa25/src/startup/memory/kmiri/user.rs#L71-L148
[expected]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/tests/expected/unistd/write.stdout
[flow]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/shims/kmiri_user_flow.rs#L1-L43
[file]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f501e08eda16bce4bb371c66f8e6599bd3ca399/user-programs/redox/original.rs#L171-L277
[files]: https://github.com/KMiri-rs/redoxfs/blob/9b63b194aec7b703c1c977f5b2dcae57f29542ae/src/mount/redox/scheme.rs
[ipc]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f501e08eda16bce4bb371c66f8e6599bd3ca399/user-programs/redox/ipc.rs
[metadata]: https://github.com/KMiri-rs/Redox/blob/a91869e2d487528a5b8be21a6845c4d58d9c9cd4/syscall/src/data.rs#L180-L226
[original]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f501e08eda16bce4bb371c66f8e6599bd3ca399/user-programs/redox/original.rs#L1-L14
[pal]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/src/platform/redox/mod.rs#L1969-L1973
[posix]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/redox-rt/src/sys.rs#L59-L70
[resource]: https://github.com/KMiri-rs/redoxfs/blob/9b63b194aec7b703c1c977f5b2dcae57f29542ae/src/mount/redox/resource.rs
[run]: https://github.com/KMiri-rs/Redox/blob/a98d43ba3f39a7607cad38b1f34664ba38b4aa25/kmiri.sh
[runner]: https://github.com/KMiri-rs/redox-os/blob/21b126b9c29e3122cab2be4b4f4b983fd7b0242d/scripts/kmiri-case.py
[runtime]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/kmiri/runtime.rs
[script]: https://github.com/KMiri-rs/Redox/blob/a91869e2d487528a5b8be21a6845c4d58d9c9cd4/kmiri-user.toml
[setup]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/kmiri/prepare.py
[std-fs]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/redox-rt/src/sys.rs#L861-L870
[steps]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/shims/kmiri_user.rs#L600-L710
[transport]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/kmiri/transport.rs#L1-L29
[truncate-c]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/tests/unistd/ftruncate.c
[unistd]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/src/header/unistd/mod.rs#L1494-L1499
[user]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f501e08eda16bce4bb371c66f8e6599bd3ca399/user-programs/kmiri-user/src/lib.rs
[write]: https://github.com/KMiri-rs/Redox/blob/a91869e2d487528a5b8be21a6845c4d58d9c9cd4/src/syscall/fs.rs#L593-L611
[write-c]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/tests/unistd/write.c
[x86]: https://github.com/KMiri-rs/Redox/blob/a91869e2d487528a5b8be21a6845c4d58d9c9cd4/src/arch/x86_64/mod.rs#L58-L70
[address-switch]: https://github.com/KMiri-rs/Redox/blob/a91869e2d487528a5b8be21a6845c4d58d9c9cd4/src/percpu.rs#L167-L241
[flow-event]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/shims/kmiri_user_flow.rs#L710-L734
[flow-irq]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/shims/kmiri_user_flow.rs#L344-L359
[flow-switch]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/shims/kmiri_user_flow.rs#L632-L708
[smp-switch]: https://github.com/KMiri-rs/Redox/blob/a91869e2d487528a5b8be21a6845c4d58d9c9cd4/src/startup/memory/kmiri/smp.rs#L37-L142
[table-switch]: https://github.com/KMiri-rs/Redox/blob/a91869e2d487528a5b8be21a6845c4d58d9c9cd4/rmm/src/arch/x86_64.rs#L60-L91
[task-switch]: https://github.com/KMiri-rs/Redox/blob/a91869e2d487528a5b8be21a6845c4d58d9c9cd4/src/startup/memory/kmiri/schedule.rs#L118-L142
[ipc-fixture]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f501e08eda16bce4bb371c66f8e6599bd3ca399/user-programs/redox/fixture.rs#L41-L129
[program-manifest]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f501e08eda16bce4bb371c66f8e6599bd3ca399/user-programs/redox/Cargo.toml
[program-backend]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f501e08eda16bce4bb371c66f8e6599bd3ca399/user-programs/kmiri-user/src/kmiri.rs#L1-L114
[program-build]: https://github.com/KMiri-rs/Redox/blob/a91869e2d487528a5b8be21a6845c4d58d9c9cd4/build.rs#L82-L87
[transport-read]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/kmiri/transport.rs#L29-L37
[mapping]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f501e08eda16bce4bb371c66f8e6599bd3ca399/user-programs/redox/original.rs#L57-L116
[pipe-library]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f6c5ce2c3cd9573019af15016c75a10eeabe6f3/user-programs/redox/original.rs#L279-L325
[extra-programs]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f501e08eda16bce4bb371c66f8e6599bd3ca399/user-programs/redox/original.rs#L38-L55
[acid-raw]: https://github.com/redox-os/acid/blob/7bac8bcf0f4022f5de4b9ab0cd6dcd306d464f2e/src/memory.rs
[raw-transport]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/kmiri/transport.rs#L110-L129
[pipe-source]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/tests/unistd/pipe.c
[fork-runtime]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/kmiri/runtime.rs#L71-L100
[fork-build]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/kmiri/prepare.py#L60-L87
[fork-kernel]: https://github.com/KMiri-rs/Redox/blob/a98d43ba3f39a7607cad38b1f34664ba38b4aa25/src/startup/memory/kmiri/user.rs#L160-L195
[fork-flow]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/shims/kmiri_user_flow.rs#L364-L391
[fork-audit]: https://github.com/KMiri-rs/redox-os/blob/21b126b9c29e3122cab2be4b4f4b983fd7b0242d/scripts/kmiri-case.py#L65-L85
[libc-stage]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/kmiri/prepare.py#L16-L48
[libc-abi]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/kmiri/prepare.py#L112-L154
[libc-call]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/kmiri/transport.rs#L73-L90
[fork-libc]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/src/header/unistd/mod.rs#L464-L479
[fork-pal]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/src/platform/redox/mod.rs#L491-L503
[fork-rt]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/redox-rt/src/proc.rs#L959-L995
[fork-hooks]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/src/header/pthread/mod.rs#L96-L166
[fork-locks]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/kmiri/transport.rs#L92-L108
[fork-start]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/shims/kmiri_user_flow.rs#L564-L594
[fork-stack]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/concurrency/thread.rs#L173-L203
