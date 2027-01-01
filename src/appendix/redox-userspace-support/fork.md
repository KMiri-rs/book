# Redox 的 fork 设计与管道测试
r[redox.user.fork.design]

[阶段 3](../redox-userspace-support.md#r-redox.user.libc.integration) 的单线程和多线程用例直接调用 relibc 的 `unistd::fork()`。Redox 创建子任务，KMiri 复制暂停的 MIR 调用栈。父任务收到子 PID，子任务在同一行收到零，两边都沿原函数返回。

| 核对项 | 证据 |
| --- | --- |
| 编译器接口 | [合成帧检查](#r-redox.user.fork.snapshot)覆盖返回目标和局部变量 |
| 运行时快照 | [两个执行流](#r-redox.user.fork.split)独立读写、释放堆内存，未初始化读取仍报错 |
| 原始库和内核 | [嵌套函数](#r-redox.user.fork.stack)连续两轮从原始库返回，父子各自释放资源 |
| 程序语义 | [管道](#r-redox.user.fork.pipe)核对描述符、消息、EOF、共享映射和私有写入 |

引导服务承担进程创建。[主线程发起](#r-redox.user.fork.worker.join)和[工作线程发起](#r-redox.user.fork.worker.futex)两种路径均通过两轮内核测试。当前未接入完整的原生进程管理器，[回调顺序](#r-redox.user.fork.hooks)待验证。分层设计见[进程和线程的资源归属](../../core-design/kernel-userspace.md#r-kernel-userspace.handoff)。

## 已实现的单线程管道测试
r[redox.user.fork.pipe]

[上游 pipe.c][pipe-source] 在创建管道后调用一次 `fork()`。子进程关闭读端，写出 `Hello World!` 并关闭写端。父进程关闭写端，申请读取 19 字节，检查长度、内容并打印。两条分支各自退出，程序没有调用 `wait`。

用 `--libc syscall` 运行时，测试通过内部请求 `0xfffe` 启动预先登记的子程序，给它一份继承的文件表。这个版本也能输出正确的消息，却无法检查 `fork` 的返回路径。换成 `--libc original` 后，[Rust 入口][pipe-library]保留上游的 `if pid == 0` 分支。

1. [库入口][fork-libc]经[平台层的克隆锁][fork-pal]进入 [`fork_impl`][fork-rt]。保存信号掩码后，[构建副本][fork-build]将汇编交接替换为 `syscall0(0xfffd)`。
2. [内核][fork-kernel]复制描述符表并调用 `AddrSpaceWrapper::try_clone`。父子可以分别关闭描述符，管道仍指向同一对象。任务进入唤醒队列前，内核把父子任务号交给[解释器][split-copy]。
3. 父任务从原栈返回。子任务使用独立的私有分配和调用栈，从同一系统调用恢复，经过 relibc 的信号掩码恢复和原始返回逻辑。两边都执行运行时清理。

### 从管道测试代码读懂恢复点
r[redox.user.fork.example]

子任务先经指针改写栈变量和堆字节，再把匿名共享页从 17 改为 23，把私有页的标记从 `0x1234` 改为 `0x5678`。写入管道后，父任务读取 12 字节和 EOF，再核对共享值 23、私有标记 `0x1234`、栈值 7 和堆值 11。把管道通知放在所有写入之后，避免父任务提前读到初值造成误判。

[运行器][fork-audit]区分 KMiri 的执行流编号与 Redox 的 PID。每轮只接受一次 `65533` 请求、一次栈快照和两次返回。返回零的执行流必须向 fd 4 写入消息，正返回值必须等于快照中的子任务号、可运行任务号和正常退出的任务号。父任务的标准输出不能替代子任务写入。

两轮实测均复制 18 层调用帧和 38 个私有分配，回收后保留 277 帧。第一轮的关键日志如下，省略平台转换和清理调用。第二轮父任务得到 PID 5，执行流 3 返回零并写入消息。

```text
[kmiri snapshot] fork 2 -> 3: 18 frames, 38 allocations
[kmiri user] flow 0: 65533 returned 3
[kmiri user] flow 1: 65533 returned 0
[kmiri user] flow 1: 553648132 returned 12
[kmiri user] flow 0: 570425347 returned 12
[kmiri user] flow 0: 570425347 returned 0
Redox task 3 exited normally
```

### 复现并排除旧的子程序入口
r[redox.user.fork.run]

在聚合仓库的 `Redox` 目录执行以下命令，使用同一个 KMiri 和不同的输出目录。第一条测试用作对照，第二条测试验证库路径。

```sh
export TMPDIR="$HOME/tmp/agents"
mkdir -p "$TMPDIR"
export MIRI="$(../tool/rustc-frame/build.sh)"
out=$(mktemp -d)
python3 redox-os/scripts/kmiri-case.py relibc/unistd/pipe "$out/direct" --libc syscall
python3 redox-os/scripts/kmiri-case.py relibc/unistd/pipe "$out/original" --libc original
```

比较两份 `console.log`。对照版出现 `65534`（`0xfffe`），库版本应出现 `65533`（`0xfffd`）。把旧版日志交给[库路径审计][fork-audit]，即使标准输出相同，也会因缺少 fork 入口和父子返回证据而失败。

核对 `original/result.json` 的 `actual_path = relibc`、`status = passed` 和 `audit_level = L1`。两轮的 `missing` 均为空，`kernel` 和 `output_ok` 均为真。页隔离由测试内的读回断言检查，运行器另外核对执行流、PID、读写和退出。回收后的帧数只要求两轮一致。

## 进程复制的验收进度
r[redox.user.fork.future]

`pipe` 验证单线程路径。多线程分别用主线程发起 fork、工作线程阻塞读管道的用例和四线程循环用例验收。

### 实现顺序与验收条件
r[redox.user.fork.order]

按下表从上到下实施。每一步先运行最小用例，再复测已有的管道路径。记录实际调用入口、断言和退出结果，验收通过后再开始下一步。旧闭包入口仅用于辨别历史日志。

| 顺序与状态 | 目标 | 进入下一步前需要的证据 |
| --- | --- | --- |
| 1，定向验收通过 | [单线程栈与私有分配复制](#r-redox.user.fork.stack) | 嵌套函数直接调用 `fork()`，父子都能返回外层。子进程改写栈和堆并通知父进程后，父进程仍读到原值。去掉管道测试的显式子闭包后，消息、EOF、页隔离和退出检查仍通过。 |
| 2，两轮内核复测通过，等级待审 | [多线程 fork](#r-redox.user.fork.threads) | 工作线程和主线程分别发起 fork，子进程只恢复调用者。再按 [`thread_fork.c` 的测试条件](acid.md#r-redox.user.acid.fork)执行 Rust 等价入口，核对 4 个线程各 3 次创建、等待和最终汇合。 |
| 3，待开始 | [`pthread_atfork` 回调](#r-redox.user.fork.hooks) | 两组回调的顺序及次数正确，跨线程注册有效。创建失败时检查父端清理、错误码和子回调缺席。 |

### 阻碍记录
r[redox.user.fork.blockers]

最初的[运行时][fork-runtime]要求测试先注册一次性子闭包。直接调用库函数时，构建副本会因缺少 `KMIRI_FORK` 返回 `ENOSYS`。换用下面的帧复制接口后，已移除注册表和合成返回函数。快照和退出时遇到的诊断见[私有分配](#r-redox.user.fork.split)与[局部变量时钟](#r-redox.user.fork.local.clock)。

### rustc 的 MIR Frame 缺少直接复制接口
r[redox.user.fork.frame]

单线程 `fork` 要保留父进程暂停时的调用栈，同时为子进程建立一份能从同一位置继续执行的栈。Redox 复制用户页表后，[KMiri 线程][fork-stack]中的 MIR 栈帧仍由解释器管理。当前工具链 `nightly-2026-11-16`（rustc `5f4effd57`）的 [`Frame`][rustc-frame] 没有实现 `Clone`。

#### 最小复现与编译器诊断
r[redox.user.fork.frame.repro]

安装该工具链的 `rustc-dev` 组件后，将下面的代码保存为 `frame.rs`。示例使用默认的指针来源类型和附加状态，单独检查 rustc 的帧接口，无需启动 Redox。

```rust,ignore
#![feature(rustc_private)]
extern crate rustc_const_eval;
use rustc_const_eval::interpret::Frame;

pub fn duplicate<'tcx>(frame: &Frame<'tcx>) -> Frame<'tcx> {
    Clone::clone(frame)
}
```

```sh
rustc +nightly-2026-11-16 --edition=2024 --crate-type=lib --emit=metadata frame.rs
```

上述命令在未应用补丁的工具链上产生以下诊断。

```text
error[E0277]: the trait bound `Frame<'tcx>: Clone` is not satisfied
 --> frame.rs:6:18
  |
6 |     Clone::clone(frame)
  |     ------------ ^^^^^ the trait `Clone` is not implemented for `Frame<'tcx>`
  |     |
  |     required by a bound introduced by this call

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0277`.
```

显式调用 `Clone::clone(frame)` 并要求返回拥有所有权的 `Frame`，可以排除只复制共享引用的情况。E0277 只说明这条复制路径在类型检查时失败，不能据此判定发生了运行时 UB。

#### 为什么读取帧字段还不够
r[redox.user.fork.frame.return]

[`current_loc()`、`return_cont()`、`return_place()` 和 `locals()`][rustc-access] 可以读取暂停位置、返回控制流、结果写入目标和局部变量。KMiri 无法直接写入构造新帧所需的全部字段。[`with_extra(self, extra)`][rustc-extra] 会消耗原帧，无法同时保留父子两份栈。

以 `outer` 中的 `let pid = inner();` 为例。若结果写到调用者的局部变量，[`Place::Local`][rustc-local] 除了局部变量编号，还保存调用者局部变量表的地址 `locals_addr`，供解释器检查目标是否仍属于当前帧。

| 恢复路径 | `inner` 返回时使用的局部变量表 | `outer` 观察到的结果 |
| --- | --- | --- |
| 父进程 | 原来的 `outer` 表 | 正 PID |
| 子进程 | 复制后的 `outer` 表，局部变量编号不变 | 0 |

若原样保留父帧的 `locals_addr`，子帧返回时的地址校验就会与新表不符。若结果目标是内存指针，还要按子进程的分配关系转换指针来源。因此下节的原型提供带映射函数的快照接口，保留普通 `Clone` 调用的编译错误。验收原型时应运行专门的快照检查。

### 已验证的编译器帧快照原型
r[redox.user.fork.snapshot]

[编译器补丁][snapshot-patch]在 `rustc_const_eval` 内增加 `Frame::try_snapshot_stack`。它从根帧向内逐帧复制。若返回位置是调用者的局部变量，副本必须改用新调用者的局部变量表地址。若局部变量或返回目标包含内存指针，接口调用外部提供的映射函数转换指针来源，保持虚拟地址或偏移不变。每帧的附加状态由调用方重建。

在聚合仓库根目录执行以下[定向检查][snapshot-check]。脚本使用 `nightly-2026-11-16` 的 rustc-dev 源码，在临时副本应用补丁并检查类型，不改已安装的工具链。

```sh
bash tool/rustc-frame/check.sh
```

检查程序借助 rustc 的编译上下文构造两层测试帧。它验证局部返回目标的重新绑定、标量对的别名、间接局部变量、宽指针元数据、可变参数和映射失败路径。附加状态用整数代替，指针使用合成的分配标识。该检查已通过。

这个原型只验证帧中值和指针的复制。以下依次验证解释器恢复、第二条执行流和 Redox 内核创建的任务。

### 在 KMiri 中恢复真实用户栈
r[redox.user.fork.restore]

在聚合仓库根目录运行 [恢复检查][restore-run]。它用[固定版本的构建脚本][restore-build]单独编译 rustc-dev 提供的 rustc_const_eval，使用 Cargo 工作区包装器将其链接到 KMiri。系统工具链保持原样。普通构建不启用这项实验。

```sh
tool/rustc-frame/restore.sh
```

检查时用户流持有一块私有堆内存并执行系统调用 123。内核返回 7 时，[解释器][restore-thread]替换暂停栈，保留帧的借用保护记录和局部数据竞争时钟。实测输出如下。

```text
[kmiri user] flow 0: 123 returned 7
[kmiri snapshot] restored 2 frames
[kmiri user] flow 0: syscall 60(0x0, 0x0, 0x0, 0x0, 0x0, 0x0)
```

这次执行恢复到原线程，使用同一组分配和指针来源。检查通过证明了真实栈能返回并读取、释放原有堆对象。下一项单独验证子线程的私有分配和两条返回路径。

### 两个用户执行流独立返回
r[redox.user.fork.split]

在聚合仓库运行 [`tool/rustc-frame/fork.sh`][split-run]。这个测试用最小内核入口指定返回寄存器，单独检查[解释器的快照操作][split-copy]。Redox 的任务创建、文件表和页表另由内核测试验证。

同一处系统调用暂停了三层 MIR 帧。快照先为七个私有分配建立新身份，再翻译栈、堆和 TLS 中的指针及 Tree Borrows 标签，保留虚拟地址和初始化掩码。两次运行分别让父、子先返回并释放堆内存。父进程收到 2，保留局部变量 7、堆字节 11 和 TLS 指针。子进程收到 0，把局部变量改为 8、堆字节改为 12，并清空自己的 TLS 指针。两种顺序都通过断言和退出清理。

开发时用同一入口复现了两次解释器故障。第一处在复制零大小局部变量时出现。

```text
thread 'rustc' (235253) panicked at /rustc-dev/5f4effd579500175af844241eb179e756190f1e7/compiler/rustc_middle/src/mir/interpret/allocation/init_mask.rs:687:37:
range should be nonempty
```

零大小对象仍需要身份和借用状态。保留这两项后，跳过空区间的字节和掩码复制。第二处发生在两边发出退出请求之后。

```text
error: internal compiler error: src/eval.rs:693:17: ending the user programs failed: deallocating 0xffffffff87fedfef[alloc314]<641> which does not point to the beginning of an object
```

线程退出时解释器按实际栈槽回收对象，用继承的用户虚拟地址计算偏移会得到错误结果。[地址解析][split-address]先识别正在回收的局部变量，再处理继承地址。复测必须检查解释器退出状态，单看两条退出请求会漏掉这个错误。

在每步执行指针来源回收的条件下，两个退出顺序和两个负例均符合预期。子进程经旧别名写入受保护的参数时，Tree Borrows 报告 `foreign write access would cause the protected tag`。[回收逻辑][fork-gc]保留悬空指针仍引用的地址，等最后一份来源消失后再移除记录。

当前快照明确拒绝 Stacked Borrows、GenMC、含解释器同步元数据的私有分配、拆散的指针来源和活动的 `catch_unwind` 帧。

### 延迟取址的局部变量误报竞争
r[redox.user.fork.local.clock]

在 Redox 目录运行 `REDOX_LIBC_MODE=original bash kmiri.sh program relibc/unistd/fork`。首次从原始 relibc 返回时，父任务得到 3，子任务得到 0。子任务随后报告了同一线程与自己的竞争。

```text
error: user program error: Data race detected between (1) creating a new allocation on thread `user flow 1` and (2) non-atomic write on thread `user flow 1` at alloc2576066
   --> relibc/syscall/src/kmiri.rs:12:17
    |
    = note: (2) just happened here
help: and (1) occurred earlier here
   --> /home/zjp/KMiri/user-programs/redox/original.rs:284:28
    |
284 |         let pid = unsafe { unistd::fork() };
    |                            ^^^^^^^^^^^^^^
```

局部变量在首次取址前只保存读写时间戳。旧实现把时间戳归给取址线程，父进程的时间值可能大于子进程当前的时钟。[修复][local-clocks]分别记录原读者和写者的向量索引，取址后将索引与时间戳一起交给内存竞争检测器。这样可以保留 fork 前后的真实访问历史。

[最小回归][local-regression]先用五次系统调用推进父进程时钟，到 fork 返回后才取局部变量的地址。旧解释器会报告子进程中的非原子写入与同一线程的读冲突。修复后父先、子先两个顺序均通过。另用堆内自引用检查指针来源，并在单独的负例中读取未初始化的第二个字节。子进程按预期报告 `memory is uninitialized at [0x1..0x2]`，说明快照保留了该字节的初始化状态。

### 完整复制调用栈和私有分配
r[redox.user.fork.stack]

在 Redox 目录执行以下命令。未指定 `MIRI` 时，脚本自动构建使用私有 rustc 解释器的 KMiri。

```sh
REDOX_LIBC_MODE=original bash kmiri.sh program relibc/unistd/fork
```

[嵌套检查][nested-entry]在外层创建局部变量、Box 和 errno，在内层保留栈地址和堆指针，直接调用 `unistd::fork()`。两次返回都核对原值和地址，子进程改写变量后两边分别返回外层并释放 Box。这是定向检查，不计作上游 `tests/unistd/fork.c` 的回调测试。

实测每轮复制 19 层帧、37 个私有分配。第一轮任务 2 创建 3，第二轮任务 4 创建 5。父执行流分别得到 3 和 5，子执行流均得到 0。四个任务正常退出，每轮回收后保留 277 帧，最后输出 `Redox program exit OK`。

### 多线程进程中只恢复调用者
r[redox.user.fork.threads]

在聚合仓库运行 [线程检查][worker-test]。主线程将堆指针写入进程全局对象并启动工作线程。工作线程看到同一指针，自己的 TLS 初始值为零。它写入堆后调用 fork，子进程继承工作线程的 TLS 和堆内容，清除全局指针并释放私有副本。父进程的工作线程与主线程仍可依次运行，主线程读到工作线程写入的 12，TLS 仍为 1。

[解释器][worker-flow]只为内核授权的线程启动关联进程资源。用 `.kmiri_process` 标记的运行时静态对象归进程所有，普通 TLS 归线程所有。[快照][worker-snapshot]从进程取得堆和全局对象，从调用线程取得栈和 TLS。该项已通过最小调度检查。[四线程原始库验证](#r-redox.user.fork.worker.futex)还覆盖了内核调度、唤醒和回收。

#### 在 Redox 上启动工作线程
r[redox.user.fork.worker.start]

在 Redox 目录运行以下命令。上游 [thread_fork.c][worker-source]要求四个工作线程各创建三个子进程，每次等待对应 PID 并休眠 1 毫秒，主线程最终汇合四次。[Rust 入口][worker-program]还检查主线程和工作线程的信号掩码相互独立。

```sh
REDOX_LIBC_MODE=original bash kmiri.sh program relibc/pthread/thread_fork
```

[构建副本][worker-stage]保留 relibc 的 pthread 属性处理、栈映射、启动互斥锁、信号掩码、等待值和析构路径。原汇编压栈和跳转改由解释器启动线程入口，TCB 由可跟踪来源的私有堆分配承载。新线程进入 `new_thread_shim`，只有创建线程使用入口函数，进程 fork 仍从同一库调用点返回。

[引导服务][worker-kernel]用同一地址空间和文件表创建工作线程。创建子进程时才复制文件表和地址空间，退出状态按父进程和子 PID 保存。当前实现限于正 PID 等待。[线程退出][worker-end]释放暂停帧和线程 TLS，最后一个线程退出才回收进程全局对象和剩余私有堆。

初次编译出现 `error[E0433]: cannot find WaitFlags in syscall`。引导内核不依赖 relibc 的标志类型。现在由 redox-rt 解析 WNOHANG，内核只接收是否非阻塞。移除临时 ABI 包中未使用的特性，并为上游指定的过时调用 usleep 加上精确的编译器检查。复测编译无警告。

#### 线程启动时失效的 TCB 借用
r[redox.user.fork.worker.tcb]

第一次启动工作线程，在写入当前线程的上下文句柄后出现以下诊断。

```text
error: user program error: reborrow through <7520100> at alloc2282358[0x3c0] is forbidden
    --> relibc/generic-rt/src/lib.rs:102:22
     |
     = note: user program error occurred here
     |
     = help: this indicates a potential bug in the program: it performed an invalid operation, but the Tree Borrows rules it violated are still experimental
     = help: see https://github.com/rust-lang/unsafe-code-guidelines/blob/master/wip/tree-borrows.md for further information
     = help: the accessed tag <7520100> has state Disabled which forbids this reborrow (acting as a child read access)
help: the accessed tag <7520100> was created here, in the initial state Reserved
    --> /home/zjp/.rustup/toolchains/nightly-2026-11-16-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/ptr/mod.rs:1166:40
     |
1166 | pub const fn from_mut<T: PointeeSized>(r: &mut T) -> *mut T {
     |                                        ^
help: the accessed tag <7520100> later transitioned to Disabled due to a foreign write access at offsets [0x3c0..0x3d0]
    --> relibc/src/pthread/mod.rs:225:17
     = help: this transition corresponds to a loss of read and write permissions
```

从临时 `&mut Tcb` 再次借用得到的裸指针存入 TLS 后，初始化代码经较早的引用写入 `thr_fd`，使新标签失效。[修复][worker-stage]让 TLS 保留创建者传入的分配指针，初始化借用只在构造过程中使用。原参数复测时，四个工作线程都能执行第一轮循环，首个子任务 4 从调用线程 3 的 13 层帧返回并退出。后续两轮各完成十二次等待与四次汇合。

#### 工作线程同时休眠时没有定时中断
r[redox.user.fork.worker.sleep]

同一命令首次回收四个子 PID 后，四次 `usleep(1000)` 都进入内核的 `SYS_NANOSLEEP`。主线程正在等待 join，所有工作线程都有唤醒期限，空闲 CPU 却没有可触发的中断。

```text
error: all started CPUs are halted and no interrupt can wake them: cpu 0 (`unnamed-1`)
  --> src/arch/x86_shared/interrupt/mod.rs:28:64
   |
28 |         crate::startup::memory::kmiri::wait_for_interrupt(true);
   |                                                                ^ the last CPU halted here
```

启动时的调度检查注册过单次定时中断，用户程序分支直接进入 kmain，未执行该注册步骤。[引导入口][worker-timer]现为多线程程序单独注册一次中断入口。[空闲循环][worker-idle]先检查各任务的绝对单调时钟期限，释放临时引用，再使用最早期限设置定时器。调度器负责恢复休眠线程。两轮复测按执行流核对了全部 24 次系统调用 162，均返回 0。

在一个确定的调度点取得进程快照。父进程保留全部线程，子进程仅恢复调用线程，给它新的任务身份，不继承其他线程的可运行队列项、等待关系或计时器回调。库内部锁需要逐项规定恢复方法，不能把应用持有的互斥锁一律解锁。按 [fork 的多线程约束](https://man7.org/linux/man-pages/man2/fork.2.html)，子进程在 exec 前只调用异步信号安全的函数。现有重建文件表和 stdio 的路径还需审查分配和加锁行为。

#### join 释放仍受保护的线程记录
r[redox.user.fork.worker.join]

在 Redox 目录运行 `REDOX_LIBC_MODE=original bash kmiri.sh program relibc/pthread/main_fork`。[主线程用例][leader-entry]让工作线程阻塞在管道读端。主线程调用 fork，子进程写一个字节后以状态 7 退出。父进程取得编码后的状态，再次等待同一 PID 得到 `ECHILD`。此时 join 释放 TCB 触发以下诊断。

```text
error: user program error: deallocation through <8956817> at alloc2286555[0x54c] is forbidden
   --> src/allocator/linked_list.rs:62:24
    |
 62 |                 return user::dealloc(ptr, layout.size(), layout.align());
    |                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ user program error occurred here
    |
    = help: this indicates a potential bug in the program: it performed an invalid operation, but the Tree Borrows rules it violated are still experimental
    = help: see https://github.com/rust-lang/unsafe-code-guidelines/blob/master/wip/tree-borrows.md for further information
    = help: the accessed tag <8956817> is foreign to the protected tag <8955978> (i.e., it is not a child)
    = help: this deallocation (acting as a foreign write access) would cause the protected tag <8955978> (currently Frozen) to become Disabled
    = help: protected tags must never be Disabled
help: the accessed tag <8956817> was created here
   --> /home/zjp/KMiri/user-programs/redox/original.rs:469:20
    |
469 |         assert_eq!(pthread_join(thread, &mut result), 0);
    |                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
help: the protected tag <8955978> was created here, in the initial state Cell
   --> /home/zjp/KMiri/user-programs/redox/original.rs:469:20
    |
469 |         assert_eq!(pthread_join(thread, &mut result), 0);
    |                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    = note: this is on thread `user flow 0`
```

`Pthread` 嵌在 TCB 中。join 和释放函数都接收了共享引用参数，Tree Borrows 会保护参数直到函数返回。分配器释放整块 TCB 时也释放了受保护的字段。[修复][join-source]用裸指针传递待回收的线程句柄，只在读取等待结果时借用 waitval，释放前取出线程 ID 和分配地址。

两轮分别回收 PID 4 和 7，第二次等待均返回 -10。两轮 join 都取得读线程的返回值 42，父进程关闭管道两端，退出后均剩余 277 个页帧。

#### 写时复制后无法唤醒 join
r[redox.user.fork.worker.futex]

运行 `python3 redox-os/scripts/kmiri-case.py relibc/pthread/thread_fork <新结果目录> --libc original`。定时器修复后，第一轮 12 次休眠都返回 0，12 个子进程均被回收，主线程却仍停在第一次 join。以下是同一轮的关键日志。

```text
[kmiri user] flow 0: syscall 240(0x160c, 0x0, 0x0, 0x0, 0x0, 0x0)
[kmiri user] flow 1: syscall 240(0x160c, 0x1, 0x7fffffff, 0x0, 0x0, 0x0)
[kmiri user] flow 1: 240 returned 0
Redox panic: panicked at src/startup/memory/kmiri/user.rs:403:13:
assertion failed: matches!(child.status, context::Status::Dead { excp: None })
```

主线程在地址 0x160c 等待。其他线程继续 fork 后，父进程写入同一私有页时换了物理页帧。旧实现按物理地址查找等待者，因此第一个工作线程的唤醒操作返回 0。最后一个工作线程退出时，内核仍有一个阻塞的主线程，触发退出断言。

[内核修复][private-futex]让私有映射使用地址空间身份和虚拟地址作为键。等待期间持有地址空间的强引用。入队、取消、超时和唤醒使用同一种键，显式共享映射仍按物理地址同步。保留原有退出断言后，复测中两轮对 0x160c 的唤醒都返回 1。

[单项运行器][worker-audit]以 seed 0 在原始 relibc 路径完成两轮。运行时内核版本为 `52c82f6d` 加 `src/syscall/futex.rs` 的修复，随后提交为 [f764f5fd][private-futex]。每轮四个工作线程各执行三次 fork，按调用线程核对正 PID、对应 waitpid 和休眠返回。两轮共 24 个子进程以状态 0 退出并被回收，24 次休眠正常返回，主线程完成 8 次 join。两轮的输出和库入口均符合预期，退出后均剩余 277 个页帧。此次记录为 `status = passed`、`actual_path = relibc`、`audit_level = pending`，尚未调整 L1 统计。

### pthread_atfork 由哪一层实现
r[redox.user.fork.hooks]

建议让 KMiri 直接解释 relibc 的回调代码，无需为 `pthread_atfork` 增加专用 shim。若解释器替库安排回调次序，测试就无法发现库自身的注册或遍历错误。

| 层次 | 需要负责的行为 |
| --- | --- |
| relibc | 保存进程级注册表，决定准备、父端和子端回调的顺序，调用用户提供的函数指针。 |
| KMiri | 解释函数指针调用，保持注册表、链表节点和指针在子进程中有效，恢复调用线程的栈与 TLS。 |
| Redox | 创建并调度子任务，建立父子独立的私有映射和可继承的文件描述符。内核无需识别回调名称或数量。 |

多线程 fork 已通过定向复测。下一步先用单线程用例检查回调顺序，再验证跨线程注册。当前 [`pthread_atfork`][fork-hooks] 将三类回调追加到线程局部链表，[`fork`][fork-libc] 正向遍历准备回调。快照会复制调用线程的 TLS，但无法从调用者的 TLS 取得其他线程注册的回调。创建失败时，现有分支还会跳过 parent 回调。仅看见 `fork::child` 不能证明任何用户回调已执行。

按 [pthread_atfork 的顺序约定](https://man7.org/linux/man-pages/man3/pthread_atfork.3.html)，将注册表归属进程，在调用时取得稳定快照，释放注册表锁后执行回调。先注册 A，再注册 B，用预先打开的管道写入短标记，分别核对以下顺序。

| 位置 | 期望记录 | 能排除的问题 |
| --- | --- | --- |
| 复制前，调用线程 | `prepare B → prepare A` | 准备回调错误地按注册顺序运行 |
| 成功后，父进程 | `parent A → parent B` | 重复运行、遗漏或进入子分支 |
| 成功后，子进程 | `child A → child B` | 新 TLS 丢失注册表，或父子使用了同一条返回路径 |

只约束各分支内部的顺序，父子谁先得到调度都可以。再让线程 A 注册、线程 B 调用 fork，检查回调在 B 的上下文执行。最后注入创建失败，确认没有子任务或子回调，父端完成清理并保留错误码。这几项应独立记录，不能从管道输出推断通过。

[fork-audit]: https://github.com/KMiri-rs/redox-os/blob/f25b8553b0fd2d9aef0032d2b0c27992bdce82ce/scripts/kmiri-case.py#L65-L90
[fork-build]: https://github.com/KMiri-rs/relibc/blob/7b9cb77c11c59352e78dd63378de43b7dad2abb5/kmiri/prepare.py#L60-L74
[fork-flow]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/shims/kmiri_user_flow.rs#L364-L391
[fork-hooks]: https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/header/pthread/mod.rs#L96-L166
[fork-kernel]: https://github.com/KMiri-rs/Redox/blob/3e90de98bf78822b0121deb2e5eebfc0e2f61062/src/startup/memory/kmiri/user.rs#L162-L198
[fork-libc]: https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/header/unistd/mod.rs#L464-L479
[fork-locks]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/kmiri/transport.rs#L92-L108
[fork-pal]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/src/platform/redox/mod.rs#L491-L503
[fork-rt]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/redox-rt/src/proc.rs#L959-L995
[fork-runtime]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/kmiri/runtime.rs#L71-L100
[fork-stack]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/concurrency/thread.rs#L173-L203
[fork-start]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/shims/kmiri_user_flow.rs#L564-L594
[pipe-library]: https://github.com/TongmingLAIC/KMiri-rs/blob/3fa4a2d2ce73f974b44f4dcb2564009299d5a8d7/user-programs/redox/original.rs#L310-L388
[pipe-source]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/tests/unistd/pipe.c
[rustc-frame]: https://github.com/rust-lang/rust/blob/5f4effd579500175af844241eb179e756190f1e7/compiler/rustc_const_eval/src/interpret/stack.rs#L61-L118
[rustc-extra]: https://github.com/rust-lang/rust/blob/5f4effd579500175af844241eb179e756190f1e7/compiler/rustc_const_eval/src/interpret/stack.rs#L262-L277
[fork-memory]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/shims/kmiri_user_flow.rs#L261-L301
[snapshot-patch]: https://github.com/TongmingLAIC/KMiri-rs/blob/8b8746c5812d8552b6e1e0eaa8c58114ac8e41aa/tool/rustc-frame/frame.patch
[snapshot-check]: https://github.com/TongmingLAIC/KMiri-rs/blob/8b8746c5812d8552b6e1e0eaa8c58114ac8e41aa/tool/rustc-frame/check.sh
[rustc-access]: https://github.com/rust-lang/rust/blob/5f4effd579500175af844241eb179e756190f1e7/compiler/rustc_const_eval/src/interpret/stack.rs#L287-L309
[rustc-local]: https://github.com/rust-lang/rust/blob/5f4effd579500175af844241eb179e756190f1e7/compiler/rustc_const_eval/src/interpret/place.rs#L183-L201

[restore-run]: https://github.com/TongmingLAIC/KMiri-rs/blob/828b543321020901ba55963155baf97e9b3f0815/tool/rustc-frame/restore.sh
[restore-build]: https://github.com/TongmingLAIC/KMiri-rs/blob/828b543321020901ba55963155baf97e9b3f0815/tool/rustc-frame/build.sh
[restore-thread]: https://github.com/KMiri-rs/KMiri/blob/d7dc3ef6c26296622779e552cfe89282a12a6ec6/src/concurrency/thread.rs#L255-L275

[split-run]: https://github.com/TongmingLAIC/KMiri-rs/blob/8e900adc57e68fafa35f89516e36c059b726fc07/tool/rustc-frame/fork.sh
[split-copy]: https://github.com/KMiri-rs/KMiri/blob/58f66a7dfae57c31b012cd7b0da9e45160f11350/src/shims/kmiri_user_flow/fork.rs
[split-address]: https://github.com/KMiri-rs/KMiri/blob/58f66a7dfae57c31b012cd7b0da9e45160f11350/src/alloc_addresses/mod.rs#L1310-L1336

[local-clocks]: https://github.com/KMiri-rs/KMiri/blob/20ad88ad9384247aafded5dffeddea73a27bca79/src/concurrency/data_race.rs#L1564-L1678
[local-regression]: https://github.com/TongmingLAIC/KMiri-rs/blob/513a60dda44623a08ab5b12512d88d5f05b35262/tool/rustc-frame/fork.rs

[nested-entry]: https://github.com/TongmingLAIC/KMiri-rs/blob/3fa4a2d2ce73f974b44f4dcb2564009299d5a8d7/user-programs/redox/original.rs#L279-L308

[fork-gc]: https://github.com/KMiri-rs/KMiri/blob/832a5959abecfb816bf70d468f819b4ff29b3e61/src/provenance_gc.rs#L251-L262

[worker-test]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f6528bbd0199acd153006916bd7f8fc1046c0de/tool/rustc-frame/thread.rs
[worker-flow]: https://github.com/KMiri-rs/KMiri/blob/d2be818743261b63ad8693d73bba272bf0c9e84c/src/shims/kmiri_user_flow.rs#L608-L626
[worker-snapshot]: https://github.com/KMiri-rs/KMiri/blob/d2be818743261b63ad8693d73bba272bf0c9e84c/src/shims/kmiri_user_flow/fork.rs#L23-L63

[worker-source]: https://github.com/KMiri-rs/relibc/blob/d61c55c3071b4f22c7c1f57b592e699f650380cb/tests/pthread/thread_fork.c
[worker-stage]: https://github.com/KMiri-rs/relibc/blob/d61c55c3071b4f22c7c1f57b592e699f650380cb/kmiri/threads.py
[worker-program]: https://github.com/TongmingLAIC/KMiri-rs/blob/e9c098e6df8a004d8163c1d463b519d9bb4a3c96/user-programs/redox/original.rs#L390-L436
[worker-kernel]: https://github.com/KMiri-rs/Redox/blob/602af600604e22ab85502a2588868a91058b0687/src/startup/memory/kmiri/user.rs#L184-L293
[worker-end]: https://github.com/KMiri-rs/KMiri/blob/e0f47390784da8f721b6223ce9cb7cb219245f9c/src/shims/kmiri_user_flow.rs#L518-L552

[worker-timer]: https://github.com/KMiri-rs/Redox/blob/e16a94a403c5dcd6ee339a7bb6fe79762bac279d/src/startup/memory/kmiri/schedule.rs#L56-L66
[worker-idle]: https://github.com/KMiri-rs/Redox/blob/e16a94a403c5dcd6ee339a7bb6fe79762bac279d/src/startup/memory/kmiri/user.rs#L376-L391

[leader-entry]: https://github.com/TongmingLAIC/KMiri-rs/blob/32ea5c9010c17d8f5820bbce681691b5039c6243/user-programs/redox/original.rs#L438-L474
[join-source]: https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/pthread/mod.rs#L262-L355

[private-futex]: https://github.com/KMiri-rs/Redox/blob/f764f5fdd5ebcf898df6bd54bf5a7d95d09e5b75/src/syscall/futex.rs#L35-L310

[worker-audit]: https://github.com/KMiri-rs/redox-os/blob/c531f3fbc948224e780003f8ece2e2ac15589a83/scripts/kmiri-case.py#L97-L204
