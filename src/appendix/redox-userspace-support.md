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

同一个测试 ID 可以走两条路径。两者都启动 Redox 内核，由内核调度 Rust 用户任务。区别在于系统调用之前执行了哪些用户态代码。

| 单项运行器参数 | 用户态调用路径 | 验证范围 |
| --- | --- | --- |
| `--libc syscall`（默认） | Rust 场景直接组织系统调用，部分复用 relibc 参数转换 | 内核分派、用户内存复制、文件或设备行为 |
| `--libc original` | Rust 翻译入口调用 relibc 的 C ABI 函数，经 Redox 平台实现和 redox-rt 发起系统调用 | 在上述路径上增加实际经过的库代码，包括返回值转换和线程局部的 `errno` |

[`Redox/relibc/kmiri/prepare.py`][setup] 在临时构建目录中选择 Redox 平台代码，接入 KMiri 的运行时和系统调用传输层。
[`runtime.rs`][runtime] 为当前用户执行流建立线程控制块（TCB）。文件场景还从内核提供的能力初始化文件描述符表和工作目录。
目前每个测试进程使用一个 Rust 用户执行流。测试不加载上游 C 二进制，也不依赖发行版的动态加载器。
翻译规则和等价性判据见 [Redox 测试适配](redox-tests.md)。

**`--libc syscall` 也会解释用户 MIR。** 这个参数选择用户程序怎样调用内核。`./kmiri.sh user` 才使用上面的固定事件脚本。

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

### 复现原始库测试并检查执行证据
r[redox.user.evidence]

沿用上例的 `MIRI` 和 `out`，按需串行运行其他测例。

```sh
python3 redox-os/scripts/kmiri-case.py relibc/fcntl/create "$out/create" --libc original
python3 redox-os/scripts/kmiri-case.py relibc/time/gettimeofday "$out/gettimeofday" --libc original
python3 redox-os/scripts/kmiri-case.py relibc/unistd/ftruncate "$out/ftruncate" --libc original
python3 redox-os/scripts/kmiri-case.py relibc/unistd/fsync "$out/fsync" --libc original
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

[arm]: https://github.com/KMiri-rs/Redox/blob/54bcd759a51fb3c75d44975ef298ef7bff73127d/src/arch/aarch64/mod.rs#L105-L117
[call]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/shims/kmiri_user_flow.rs#L853-L881
[console]: https://github.com/TongmingLAIC/KMiri-rs/blob/a2ac3a989440c8a0b2499a77ab521741519c7e9a/user-programs/redox/console.rs
[debug]: https://github.com/KMiri-rs/Redox/blob/54bcd759a51fb3c75d44975ef298ef7bff73127d/src/scheme/debug.rs#L169-L188
[dispatch]: https://github.com/KMiri-rs/Redox/blob/54bcd759a51fb3c75d44975ef298ef7bff73127d/src/syscall/mod.rs
[enter]: https://github.com/KMiri-rs/Redox/blob/54bcd759a51fb3c75d44975ef298ef7bff73127d/src/startup/memory/kmiri/user.rs#L71-L141
[expected]: https://github.com/KMiri-rs/relibc/blob/14b132be4a6c2cc7789d3d0e004b0383e89825f2/tests/expected/unistd/write.stdout
[flow]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/shims/kmiri_user_flow.rs#L1-L43
[file]: https://github.com/TongmingLAIC/KMiri-rs/blob/a2ac3a989440c8a0b2499a77ab521741519c7e9a/user-programs/redox/original.rs#L128-L234
[files]: https://github.com/KMiri-rs/redoxfs/blob/9b63b194aec7b703c1c977f5b2dcae57f29542ae/src/mount/redox/scheme.rs
[ipc]: https://github.com/TongmingLAIC/KMiri-rs/blob/a2ac3a989440c8a0b2499a77ab521741519c7e9a/user-programs/redox/ipc.rs
[metadata]: https://github.com/KMiri-rs/Redox/blob/54bcd759a51fb3c75d44975ef298ef7bff73127d/syscall/src/data.rs#L180-L226
[original]: https://github.com/TongmingLAIC/KMiri-rs/blob/a2ac3a989440c8a0b2499a77ab521741519c7e9a/user-programs/redox/original.rs#L1-L14
[pal]: https://github.com/KMiri-rs/relibc/blob/14b132be4a6c2cc7789d3d0e004b0383e89825f2/src/platform/redox/mod.rs#L1969-L1973
[posix]: https://github.com/KMiri-rs/relibc/blob/14b132be4a6c2cc7789d3d0e004b0383e89825f2/redox-rt/src/sys.rs#L59-L70
[resource]: https://github.com/KMiri-rs/redoxfs/blob/9b63b194aec7b703c1c977f5b2dcae57f29542ae/src/mount/redox/resource.rs
[run]: https://github.com/KMiri-rs/Redox/blob/54bcd759a51fb3c75d44975ef298ef7bff73127d/kmiri.sh
[runner]: https://github.com/KMiri-rs/redox-os/blob/d95cd81a7bfd73b376df7d6e247a4dc2596a20ec/scripts/kmiri-case.py
[runtime]: https://github.com/KMiri-rs/relibc/blob/14b132be4a6c2cc7789d3d0e004b0383e89825f2/kmiri/runtime.rs
[script]: https://github.com/KMiri-rs/Redox/blob/54bcd759a51fb3c75d44975ef298ef7bff73127d/kmiri-user.toml
[setup]: https://github.com/KMiri-rs/relibc/blob/14b132be4a6c2cc7789d3d0e004b0383e89825f2/kmiri/prepare.py
[std-fs]: https://github.com/KMiri-rs/relibc/blob/14b132be4a6c2cc7789d3d0e004b0383e89825f2/redox-rt/src/sys.rs#L861-L870
[steps]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/shims/kmiri_user.rs#L600-L710
[transport]: https://github.com/KMiri-rs/relibc/blob/14b132be4a6c2cc7789d3d0e004b0383e89825f2/kmiri/transport.rs#L1-L29
[truncate-c]: https://github.com/KMiri-rs/relibc/blob/14b132be4a6c2cc7789d3d0e004b0383e89825f2/tests/unistd/ftruncate.c
[unistd]: https://github.com/KMiri-rs/relibc/blob/14b132be4a6c2cc7789d3d0e004b0383e89825f2/src/header/unistd/mod.rs#L1494-L1499
[user]: https://github.com/TongmingLAIC/KMiri-rs/blob/a2ac3a989440c8a0b2499a77ab521741519c7e9a/user-programs/kmiri-user/src/lib.rs
[write]: https://github.com/KMiri-rs/Redox/blob/54bcd759a51fb3c75d44975ef298ef7bff73127d/src/syscall/fs.rs#L593-L611
[write-c]: https://github.com/KMiri-rs/relibc/blob/14b132be4a6c2cc7789d3d0e004b0383e89825f2/tests/unistd/write.c
[x86]: https://github.com/KMiri-rs/Redox/blob/54bcd759a51fb3c75d44975ef298ef7bff73127d/src/arch/x86_64/mod.rs#L58-L70
