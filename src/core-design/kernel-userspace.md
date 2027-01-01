# 解释执行内核的原生用户态测试
r[kernel-userspace.overview]

一次 `write` 成功后，程序关闭描述符，再写一次。第二次调用应当怎样失败？内核要拒绝已关闭的描述符，系统库要把错误转换成 `-1` 并设置 `errno`，用户程序还要走到检查错误的分支。只核对控制台上出现了第一行文字，无法回答后两个问题。

KMiri 的目标是**在同一次解释执行中启动目标内核，运行用户程序和系统库，让程序根据内核实际返回的结果继续执行**。这里的“原生”指尽量保留目标系统的接口、实现和测试判据。当前 KMiri 解释 Rust MIR。上游测试若用 C 编写，可先把入口和断言翻译成 Rust，再调用系统库的原始 Rust 实现。这样的结果按翻译用例统计。

## 整体思路
r[kernel-userspace.design]

先确定测试覆盖的调用边界。验证系统调用 ABI 时，用户程序可以直接传递参数。验证库如何处理短读、错误码或线程状态时，必须让调用经过相应的库函数。两条路径都要启动内核。以带页表的 Redox 为例，一次调用的控制流如下。

```text
用户测试       调用库函数 ────────────────────────────→ 检查返回值、errno 和数据
                   ↓                                            ↑
系统库         处理参数，将缓冲区放入用户映射            取回数据，转换错误
                   ↓                                            ↑
KMiri          记录暂停点和返回位置                     恢复对应的 MIR 调用栈
                   ↓                                            ↑
内核           接收调用 → 检查地址和权限 → 执行或阻塞 → 调度后交付结果
```

1. **启动。** 内核建立任务、页表和初始资源。用户运行时接收文件表等启动信息，初始化库状态。运行器选择测试入口，提供输入和所需服务。
2. **进入内核。** 用户代码运行到系统调用时，KMiri 暂停这条执行流。内核移植层通过 `kern_miri_user_step` 取得事件和执行位置，交给相应处理路径。访问用户映射时，[页表翻译](kernel-page-tables.md#r-kernel-page-tables.features)还可能产生缺页事件。
3. **阻塞与恢复。** 如果读管道的任务阻塞，内核可以调度写端运行。KMiri 依据内核重新选中的上下文恢复对应的栈，把结果写回原调用的返回位置。此后由程序决定是否重试、退出或执行下一条断言。
4. **退出。** 分别核对程序断言、实际调用路径和资源回收。重复运行同一用例能发现只在第二次启动时暴露的残留状态。页帧数稳定是一项回收证据，不能单独证明所有资源都已释放。

这里有两类地址。解释器分配的 Rust 对象有指针来源和借用状态。内核接收的用户虚拟地址由当前任务的页表解释。把 Rust 指针转成整数不能自动建立用户映射。系统库适配层要明确哪些字节交给内核、哪些字节可以拷回，尤其要保留短读长度和错误路径。详见[控制台写入的暂停与恢复](../appendix/redox-userspace-support.md#r-redox.user.switch.flow)。

## 路线图
r[kernel-userspace.roadmap]

沿着同一个文件写入用例，可以观察适配工作如何从测试入口移到系统库、运行时和解释器。下表以 Redox 的实测范围标注进度。已有后端满足要求时，直接从能覆盖目标行为的阶段开始。

| 阶段 | 测例保留什么 | 公共实现要承担什么 | 当前完成情况 |
| --- | --- | --- | --- |
| 1．脚本重放 | 固定请求、参数和预期结果 | 在目标内核上重放请求，核对内存和返回值 | 已能重放。原测试控制流未执行 |
| 2．解释 Rust 用户程序 | 循环、分支、断言，直接发起 syscall | 暂停和恢复用户执行流，提供用户地址读写接口 | 已有可运行的 Rust 对照用例 |
| 3．解释目标系统库 | 测试调用 `unistd::write` 等原始库入口 | 适配库的架构相关操作、启动状态和用户缓冲区 | 部分完成。已覆盖文件、管道、映射、时钟和部分进程线程路径 |
| 4．接入 Rust 标准库 | 保留 `std::fs` 等标准接口 | 补齐目标平台的标准库后端、进程启动、线程与退出路径 | 尚未完整接入 |
| 5．直接选择上游 Rust 测试 | 原入口、辅助函数、断言及错误分支 | 从外部提供构建配置、参数、文件、服务和测试发现 | 长期目标，需验证原入口确实执行 |

阶段说明测试能保留多少原始代码。[等价性等级](../appendix/redox-tests.md#r-redox.tests.levels)另行衡量上游判据是否全部覆盖。例如 Rust 入口调用原始 relibc 且满足全部 C 用例判据，可评为 L1。原始 C 程序实际执行才可计入 L0。直接测原始 syscall ABI 的用例单列。选择 `--libc original` 只指定运行路径。

## 分层任务清单与完成情况
r[kernel-userspace.tasks]

移植新内核时，可按下表从上到下核对一条最短的成功路径和一条失败路径，再增加阻塞、并发和进程创建。完成情况以本文所链接的 Redox 版本为准。

| 负责层 | 已验证的任务 | 还要完成或逐项验证的任务 |
| --- | --- | --- |
| KMiri | 在系统调用处暂停和恢复 MIR；隔离私有堆和 TLS；复制调用栈、指针来源、初始化掩码和借用状态；回收执行流 | 扩大快照可接受的状态范围，验证更多内存模型和同步对象。见[快照限制](#r-kernel-userspace.snapshot) |
| 内核 | 启动用户上下文，处理系统调用、缺页、管道阻塞、线程调度和定时唤醒；复制地址空间和文件表；回收指定子 PID | 当前引导服务只覆盖部分进程操作。等待任意子进程、更多等待选项和完整进程服务仍需独立验收 |
| 系统库与运行时 | 初始化文件表和线程状态，传输用户缓冲区，执行原始库的错误转换、线程创建、等待和析构 | 补齐进程级 `pthread_atfork` 注册与回调顺序，继续移除测试入口里的专用初始化，接入标准库 |
| 测例与运行器 | 对照上游源码翻译 Rust 入口，记录库函数、系统调用、输出和退出结果，按测试 ID 统计 | 审核新用例的等价性，补足未覆盖的分支；对可复用的上游 Rust 测试直接执行原入口 |

[运行器的 11 个测试 ID](../appendix/redox-userspace-support.md#r-redox.user.library.coverage)中有 **9 个 L1 和 1 个 raw-ABI**。此外，`relibc/pthread/thread_fork` 的两轮运行已通过，等价性等级仍为 `pending`。它属于[默认清单之外的扩展用例](../appendix/redox.md#r-redox.coverage.system)。嵌套调用和主线程发起 fork 属于补充回归，未增加上游测试数。

## 实例一：从 relibc 的 write 看一次往返
r[kernel-userspace.write]

[上游 C 测试][write-c]的 [Rust 入口][write-rs]调用 `unistd::write`，写入带换行的 13 字节。入口另外检查关闭后的错误路径。以下摘录保留了测试里仍需使用的专用接口。

```rust,ignore
relibc::kmiri::with_runtime(|| {
    let msg = b"Hello World!\n";
    let send = || unsafe { unistd::write(1, msg.as_ptr().cast(), msg.len()) };
    assert_eq!(send(), 13);
    assert_eq!(kmiri_user::syscall(::syscall::SYS_CLOSE, &[1]), 0);
    assert_eq!(send(), -1);
    assert_eq!(relibc::platform::ERRNO.get(), ::syscall::EBADF);
});
```

- [运行时][runtime]负责初始化库环境。两次写入都调用 relibc。中间的关闭直接使用系统调用，因此这个用例不能证明 relibc 的 `close` 路径已覆盖。
- [传输层][transport]把字节通过 `UPtr` 写入从 `0x1700` 开始的用户缓冲区，向内核提交描述符、用户地址和实际长度。当前引导页只预留到 `0x2000`，输入超出容量会返回 `E2BIG`。读操作则只复制内核实际返回的字节数。
- [内核入口][kernel]分派请求。第一次输出和返回长度由内核执行结果决定。第二次由库把错误转换成 C 接口的返回值和线程局部的 `errno`。只比较输出会漏掉这条错误路径。

相反，[ACID 的 efault 用例](../appendix/redox-userspace-support/acid.md#r-redox.user.acid.efault)故意传入非法整数地址。若先在库里用它构造 Rust 切片，可能在内核检查地址前就触发未定义行为。此时应保留原测试的 raw syscall 边界。

## 实例二：让一次 fork 在两个进程里返回
r[kernel-userspace.fork]

普通系统调用只需恢复一个调用者。`fork` 成功后要恢复两次，还要保证子进程能从嵌套函数返回，继续使用调用前创建的对象。早期适配用显式子闭包描述子进程的动作，无法检验原函数的局部变量和返回目标。现在[工作线程入口][worker]直接调用库函数。下面省略输出、信号掩码和休眠检查，展示分支和等待。

```rust,ignore
let pid = unsafe { unistd::fork() };
if pid == 0 {
    unistd::_exit(0);
}
assert!(pid > 0);
assert_eq!(unsafe { waitpid(pid, core::ptr::null_mut(), 0) }, pid);
```

### 系统库和内核如何交接
r[kernel-userspace.handoff]

[relibc 的构建脚本][prepare]在源码副本中替换依赖汇编的交接点。调用仍经过 `unistd::fork` 和 Redox 平台实现。适配后的运行时用 `syscall0(0xfffd)` 向[引导服务][process]请求创建子进程。这是本移植使用的内部约定。测试没有启动完整发行版的进程管理器。

Redox 创建子任务，复制文件表和地址空间，设置子任务的执行位置和返回值。父子可以通过继承的管道端点通信。私有页沿内核的写时复制路径分离，显式共享映射继续共享。KMiri 则要复制内核页表看不到的 MIR 局部变量和解释器分配。两部分缺一不可。

| 内核交给 KMiri 的操作 | 解释器负责的状态变化 |
| --- | --- |
| `kern_miri_user_thread` | 将新线程入口关联到已有进程。共享进程堆和进程全局对象，建立独立的栈和 TLS |
| `kern_miri_user_fork` | 复制暂停在系统调用处的调用线程，建立新进程。父进程保留其他线程，子进程只恢复调用者 |
| `kern_miri_user_end` | 释放结束的执行流及其线程资源，最后一个线程离开时再回收进程资源 |

[线程启动适配][threads]保留 relibc 的线程属性、启动锁、信号掩码、返回值等待和析构逻辑。新建 pthread 需要指定入口函数。fork 则沿[已有执行流][flow]的返回位置继续执行，父进程取得正 PID，子进程取得 0。

### KMiri 如何复制解释器状态
r[kernel-userspace.snapshot]

rustc 的 MIR `Frame` 没有可直接使用的整栈复制接口。[编译器补丁][patch]增加 `Frame::try_snapshot_stack`。[构建脚本][build]核对 rustc 提交，使用已安装的 `rustc-dev` 构建私有的 `rustc_const_eval` 副本并接入 KMiri。合成两层帧只验证接口。下面各项还需要运行时快照和实际内核测试验证。

| 要保留的语义 | KMiri 的实现 | 如果遗漏会怎样 |
| --- | --- | --- |
| 函数返回位置 | [复制暂停的调用栈][snapshot]，重映射局部变量、返回目标和待写回的位置 | 子进程可能只能从预设入口开始，无法返回外层函数 |
| 私有对象身份 | 先为所有私有分配建立新身份，再改写指针中的分配 ID 和借用标签。堆对象实际复制，允许自引用和环 | 子进程的指针可能仍指向父进程对象 |
| 未初始化字节和借用保护 | 复制初始化掩码、Tree Borrows 的树和活跃帧的保护器 | 子进程可能错误接受未初始化读取，或允许旧指针写入受保护参数 |
| 并发访问历史 | 保留读写时钟，重映射缓冲中的指针。对 fork 后才取址的局部变量保留原读写线程的索引 | [延迟取址](../appendix/redox-userspace-support/fork.md#r-redox.user.fork.local.clock)可能触发错误的数据竞争报告 |
| 进程与线程所有权 | 从进程取得堆和标有 `.kmiri_process` 的全局对象，从调用者取得栈和 TLS。退出时按所有者清理，并回收失去来源引用的继承地址 | 同一进程内的工作线程可能看不到共享状态，或退出过早释放其他线程仍在使用的对象 |

当前快照路径使用 Tree Borrows，遇到 Stacked Borrows、GenMC、碎片化的指针或含解释器内部同步对象的私有分配会明确拒绝。定向负例要求子进程在 fork 返回零后仍能报告未初始化读取和违反借用保护的写入。父子均能正常退出只能覆盖正例。

### 三个子任务及验收结果
r[kernel-userspace.acceptance]

这三个子任务属于[路线图](#r-kernel-userspace.roadmap)的系统库阶段。这里分别记录解释器接入、实际内核运行和上游等价性审查。

| 子任务 | 实际检查 | 状态 |
| --- | --- | --- |
| 单线程 fork | [嵌套函数](../appendix/redox-userspace-support/fork.md#r-redox.user.fork.stack)检查栈、堆、指针和 TLS；[管道](../appendix/redox-userspace-support/fork.md#r-redox.user.fork.pipe)检查继承、12 字节消息、EOF、私有写入和共享映射 | 各通过两轮，管道评为 L1 |
| 多线程 fork | [主线程发起](../appendix/redox-userspace-support/fork.md#r-redox.user.fork.worker.join)时读线程阻塞，子进程写一个字节后以状态 7 退出，父进程重复等待得到 `ECHILD`，join 取回 42。[工作线程发起][worker-c]时每轮 4 个线程各循环 3 次 | 两种入口各通过两轮。工作线程用例共回收 24 个子进程、完成 24 次休眠和 8 次 join，两轮退出后均剩 277 个页帧，等级待审 |
| `pthread_atfork` | 由 relibc 维护进程级注册表，验证跨线程注册、继承、prepare 逆序、parent 和 child 正序，以及失败时的回调次数和错误码 | [待实现和验证](../appendix/redox-userspace-support/fork.md#r-redox.user.fork.hooks) |

两处故障说明了为什么要确认问题所在的层次。

- **系统库释放线程记录。** `pthread_join` 通过引用把嵌在 TCB 中的线程记录传给回收函数。释放整个 TCB 时，引用参数仍受保护。[修复][join]用裸指针传递待回收的句柄，只在读取等待值时借用对应字段，释放前结束借用。
- **内核唤醒等待者。** 主线程等待 join 期间，另一个线程 fork 后写入私有页，触发写时复制。虚拟地址相同，物理页帧已经改变。按物理地址查找时，唤醒返回 0。[内核修复][futex]对私有映射使用地址空间身份和虚拟地址，对共享映射保留物理地址。两轮[复测](../appendix/redox-userspace-support/fork.md#r-redox.user.fork.worker.futex)的唤醒都返回 1。

### 怎样复核一次运行
r[kernel-userspace.replay]

在 Redox 内核仓库目录执行以下单项命令。结果目录应当尚未创建。

```sh
python3 redox-os/scripts/kmiri-case.py relibc/pthread/thread_fork \
    "$HOME/tmp/agents/redox-thread-fork-$(date +%s)" --libc original
```

先看 `result.json` 的 `status`、`actual_path` 和 `audit_level`，再对照 `console.log`。[运行器][runner]按轮检查库入口和输出，按执行流关联正 PID、对应的 waitpid 和休眠返回，并核对子进程的零返回与退出。四个线程之间的输出允许交错，同一个线程的循环次序必须保持。这样能识别总次数正确但某个线程少执行一次的情况。

[flow]: https://github.com/KMiri-rs/KMiri/blob/e0f47390784da8f721b6223ce9cb7cb219245f9c/src/shims/kmiri_user_flow.rs#L505-L664
[snapshot]: https://github.com/KMiri-rs/KMiri/blob/e0f47390784da8f721b6223ce9cb7cb219245f9c/src/shims/kmiri_user_flow/fork.rs
[kernel]: https://github.com/KMiri-rs/Redox/blob/f764f5fdd5ebcf898df6bd54bf5a7d95d09e5b75/src/startup/memory/kmiri/user.rs#L64-L157
[process]: https://github.com/KMiri-rs/Redox/blob/f764f5fdd5ebcf898df6bd54bf5a7d95d09e5b75/src/startup/memory/kmiri/user.rs#L185-L293
[futex]: https://github.com/KMiri-rs/Redox/blob/f764f5fdd5ebcf898df6bd54bf5a7d95d09e5b75/src/syscall/futex.rs#L35-L309
[write-c]: https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/write.c
[runtime]: https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/kmiri/runtime.rs
[transport]: https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/kmiri/transport.rs#L1-L39
[prepare]: https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/kmiri/prepare.py#L60-L74
[threads]: https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/kmiri/threads.py
[join]: https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/pthread/mod.rs#L262-L355
[worker-c]: https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pthread/thread_fork.c
[runner]: https://github.com/KMiri-rs/redox-os/blob/c531f3fbc948224e780003f8ece2e2ac15589a83/scripts/kmiri-case.py#L97-L204
[write-rs]: https://github.com/TongmingLAIC/KMiri-rs/blob/d3e34d579c70a1a21b3f963bde7a1f06cc1d4d38/user-programs/redox/original.rs#L1-L14
[worker]: https://github.com/TongmingLAIC/KMiri-rs/blob/d3e34d579c70a1a21b3f963bde7a1f06cc1d4d38/user-programs/redox/original.rs#L390-L436
[patch]: https://github.com/TongmingLAIC/KMiri-rs/blob/d3e34d579c70a1a21b3f963bde7a1f06cc1d4d38/tool/rustc-frame/frame.patch
[build]: https://github.com/TongmingLAIC/KMiri-rs/blob/d3e34d579c70a1a21b3f963bde7a1f06cc1d4d38/tool/rustc-frame/build.sh
