# Redox 的 fork 设计与管道测试
r[redox.user.fork.design]

[阶段 3](../redox-userspace-support.md#r-redox.user.libc.integration) 已经能解释管道测试所需的单线程 `fork`。父任务调用 relibc，得到正 PID。子任务在相同的系统调用恢复点收到零，由 KMiri 启动预先登记的 Rust 闭包。**当前能继承用户映射和文件描述符，仍需测试显式提供子分支。**

| 能力 | 当前实现 | 尚未覆盖 |
| --- | --- | --- |
| 创建子进程 | 引导代码创建 Redox 任务，复制文件表和写时复制映射 | 原生进程管理器、完整的进程生命周期 |
| 恢复调用者 | 父任务沿原栈返回，子任务在独立栈上进入闭包 | [复制 MIR 调用栈和私有分配](#r-redox.user.fork.stack)，让普通函数在父子进程分别返回 |
| 线程状态 | 每个进程一条用户执行流，子任务重建必要的库状态 | [多线程进程中只恢复调用者](#r-redox.user.fork.threads) |
| fork 回调 | 经过 relibc 返回分支，管道测试没有注册回调 | [继承注册表并验证回调顺序](#r-redox.user.fork.hooks) |

## 已实现的单线程管道测试
r[redox.user.fork.pipe]

[上游 pipe.c][pipe-source] 在创建管道后调用一次 `fork()`。子进程关闭读端，写出 `Hello World!` 并关闭写端。父进程关闭写端，申请读取 19 字节，检查长度、内容并打印。两条分支各自退出，程序没有调用 `wait`。

用 `--libc syscall` 运行时，测试通过内部请求 `0xfffe` 启动预先登记的子程序，给它一份继承的文件表。这个版本也能输出正确的消息，却无法检查 `fork` 的返回路径。换成 `--libc original` 后，[Rust 翻译入口][pipe-library]把子分支写成闭包，只携带描述符编号和用户地址。运行过程如下。

1. **保存调用点。** [运行时][fork-runtime]登记一次性的子分支，再调用 `unistd::fork`。Redox 平台实现进入 `redox_rt::proc::fork_impl`，保存信号掩码。[临时构建副本][fork-build]在原本调用汇编包装函数的位置发出内部请求 `0xfffd`。这两个请求号仅供 KMiri 引导环境使用。
2. **复制内核状态。** [引导代码][fork-kernel]复制描述符表，父子可以独立关闭各自的描述符，底层仍指向同一管道。Redox 用 `AddrSpaceWrapper::try_clone` 建立写时复制映射，给子任务设置父任务保存的程序位置和栈指针，再将子任务加入调度队列。引导环境以子任务的调试编号作为返回给父任务的正 PID。
3. **区分两次返回。** [KMiri][fork-flow]核对恢复位置和返回值。子任务在同一调用点以零恢复时才进入登记的闭包。它重新取得文件表访问句柄，恢复信号掩码和 errno，执行 relibc 的子分支返回逻辑。父执行流收到正 PID，继续执行父分支。两条执行流各有自己的解释器栈。
4. **核对隔离与通信。** 父任务在 fork 前向用户地址 `0x1200` 写入 `0x1234`。子任务读到原值，将其改为 `0x5678` 并读回，再向 fd 4 写入 12 字节。父任务从 fd 3 读到消息，再读得到 EOF，此时标记仍为 `0x1234`。这同时检查了私有页隔离和最后一个写端的关闭。

一次两轮运行中，父执行流 0 和 2 分别收到 PID 3 和 5，子执行流 1 和 3 分别写入管道。每轮回收后均剩 277 帧。[运行器][fork-audit]按轮核对返回 PID 和正常退出的任务号，区分子任务的管道写入和父任务的标准输出，并拒绝出现旧请求 `0xfffe` 的日志。编号可以变化。

L1 只表示保留了这个管道用例的判据。这里由引导代码承担单线程进程创建，未运行用户态进程管理器。显式子分支替代了原生栈复制，运行时只重建所需的线程局部状态。这个结果不能推及任意私有堆对象、已注册的 `pthread_atfork` 回调或多线程程序。

### 从管道测试代码读懂恢复点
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

以下摘录同一轮的日志，省略文件表初始化、关闭和打印等调用。可用[复现命令](#r-redox.user.fork.run)生成完整日志。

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

### 复现并排除旧的子程序入口
r[redox.user.fork.run]

在聚合仓库的 `Redox` 目录执行以下命令，使用同一个 KMiri 和不同的输出目录。第一条测试用作对照，第二条测试验证库路径。

```sh
export MIRI="$(realpath ../kmiri/target/release/miri)"
out=$(mktemp -d)
python3 redox-os/scripts/kmiri-case.py relibc/unistd/pipe "$out/direct" --libc syscall
python3 redox-os/scripts/kmiri-case.py relibc/unistd/pipe "$out/original" --libc original
```

比较两份 `console.log`。对照版出现 `65534`（`0xfffe`），库版本应出现 `65533`（`0xfffd`）。把旧版日志交给[库路径审计][fork-audit]，即使标准输出相同，也会因缺少 fork 入口和父子返回证据而失败。

核对 `original/result.json` 的 `actual_path = relibc`、`status = passed` 和 `audit_level = L1`。两轮的 `missing` 均为空，`kernel` 和 `output_ok` 均为真。页隔离由测试内的读回断言检查，运行器另外核对执行流、PID、读写和退出。回收后的帧数只要求两轮一致。

## 待实现的进程复制语义
r[redox.user.fork.future]

以下是后续设计与验收目标。当前 `pipe` 只验证了上面的单线程路径。

### 实现顺序与验收条件
r[redox.user.fork.order]

按下表从上到下实施。每一步先运行最小用例，再复测已有的管道路径。记录实际调用入口、断言和退出结果，验收通过后再开始下一步。当前带闭包的管道测试是回归基线。

| 顺序与状态 | 目标 | 进入下一步前需要的证据 |
| --- | --- | --- |
| 1，当前阻碍 | [单线程栈与私有分配复制](#r-redox.user.fork.stack) | 嵌套函数直接调用 `fork()`，父子都能返回外层。子进程改写栈和堆并通知父进程后，父进程仍读到原值。去掉管道测试的显式子闭包后，消息、EOF、页隔离和退出检查仍通过。 |
| 2，待开始 | [多线程 fork](#r-redox.user.fork.threads) | 工作线程和主线程分别发起 fork，子进程只恢复调用者。再按 [`thread_fork.c` 的测试条件](acid.md#r-redox.user.acid.fork)执行 Rust 等价入口，核对 4 个线程各 3 次创建、等待和最终汇合。 |
| 3，待开始 | [`pthread_atfork` 回调](#r-redox.user.fork.hooks) | 两组回调的顺序及次数正确，跨线程注册有效。创建失败时检查父端清理、错误码和子回调缺席。 |

### 阻碍记录
r[redox.user.fork.blockers]

**第 1 步，尚未解决。** 已核对源码并单独复现帧复制的编译错误，尚未运行去掉闭包的管道测试。

- **普通调用无法进入当前引导服务。** [临时构建的 `fork_impl`][fork-build] 从 `KMIRI_FORK` 取出一次性闭包，未登记时返回 `ENOSYS`。直接删掉测试闭包会在发出 `0xfffd` 前中止。第一项定向验证应区分库内提前返回与内核已经收到请求。
- **子任务缺少可恢复的调用栈。** [当前子任务入口][fork-start]用新栈执行闭包。当前工具链缺少[直接复制 MIR 栈帧的接口](#r-redox.user.fork.frame)。独立副本中的[帧快照原型](#r-redox.user.fork.snapshot)已通过定向检查，KMiri 尚未接入。
- **复制用户映射仍未覆盖解释器私有分配。** [KMiri 的内存访问检查][fork-memory]按执行流识别私有堆和线程局部存储。若子任务沿用父任务的分配标识，可能触发跨执行流访问检查。用下节的栈指针和堆缓冲区分别验证，保留现有隔离检查。

后续遇到阻碍时，在对应步骤下补充源码版本、复现命令、预期行为、首次出现差异的位置和原始诊断。解决后追加修复提交及同条件复测结果。未执行的设计风险与实际失败分开记录。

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

**第 1 步仍未通过。** 这个原型只复制帧中的值和指针信息。还要在 KMiri 中接入该接口，复制实际分配内容，处理借用和数据竞争跟踪状态，并让子任务恢复到暂停的调用点。以下嵌套函数和去掉闭包的管道测试尚未运行。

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

这次执行恢复到原线程，使用同一组分配和指针来源。检查通过证明了真实栈能返回并读取、释放原有堆对象。子线程的私有分配、指针重映射和两条返回路径仍需独立验证。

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

[最小回归][local-regression]先用五次系统调用推进父进程时钟，到 fork 返回后才取局部变量的地址。旧解释器会报告 子进程中的非原子写入 与同一线程的读冲突。修复后父先、子先两个顺序均通过。另用堆内自引用检查指针来源，并在单独的负例中读取未初始化的第二个字节。子进程按预期报告 `memory is uninitialized at [0x1..0x2]`，说明快照保留了该字节的初始化状态。

### 完整复制调用栈和私有分配
r[redox.user.fork.stack]

先让单线程程序在嵌套函数中直接调用 `unistd::fork()`。Redox 已复制用户页表，但 [KMiri 线程][fork-stack]还保存 MIR 调用帧、栈地址记录和活跃分配。仅复制栈指针或一段字节无法恢复局部变量、返回位置和借用关系。

1. 在用户执行流因 fork 暂停、结果尚未写回时，保存调用者的用户帧、返回目标、局部变量和栈分配记录。内核正在处理请求的帧留在内核。父子各自完成同一个待返回调用，分别写回正 PID 和零。
2. 为子进程建立独立的私有分配视图。保持用户可见地址与别名关系，处理栈、堆和 TLS 中相互引用的指针、来源信息、初始化状态和借用跟踪。显式共享的映射仍指向共享对象。复制失败时撤销半建的子任务和资源，只让父任务收到错误。
3. 用两层函数保存栈变量、指向它的指针和一个堆缓冲区。父子从同一行继续，各自修改并返回上层，再检查私有值互不影响、共享管道仍能通信。子任务退出后父任务继续读取并释放自己的对象。通过这个用例后，才能尝试移除管道测试中的闭包。

例如，下面是目标接口的伪代码。外层函数持有栈变量和堆对象，内层函数只知道如何调用普通的 `fork`。它不再接收子任务闭包。

```text
outer():
    local = 7
    buffer = heap([11])
    pid = inner(&local, buffer)
    if pid == 0:
        assert (local, buffer[0]) == (8, 12)
        write(pipe, "done")
        exit(0)
    assert pid > 0
    read_exact(pipe, "done")
    assert (local, buffer[0]) == (7, 11)

inner(pointer, buffer):
    pid = fork()
    if pid == 0:
        *pointer = 8
        buffer[0] = 12
    return pid
```

先等子进程发出消息再读父进程的值，可以排除父进程检查得太早造成的假通过。若只复制当前帧，子进程无法返回 `outer`。若两个进程仍指向同一份私有分配，父进程会读到被改写的值。

### 多线程进程中只恢复调用者
r[redox.user.fork.threads]

先区分进程共享状态和调用线程状态。当前构建把文件表、工作目录和部分锁放在线程局部存储中，[锁地址转换][fork-locks]也按线程分配槽位。多个线程共享一个进程时，需要让它们看到同一文件表、工作目录、堆和锁地址，分别维护 TCB、errno、信号掩码与调用栈。

在一个确定的调度点取得进程快照。父进程保留全部线程，子进程仅恢复调用线程，给它新的任务身份，不继承其他线程的可运行队列项、等待关系或计时器回调。库内部锁需要逐项规定恢复方法，不能把应用持有的互斥锁一律解锁。按 [fork 的多线程约束](https://man7.org/linux/man-pages/man2/fork.2.html)，子进程在 exec 前只调用异步信号安全的函数。现有重建文件表和 stdio 的路径还需审查分配和加锁行为。

最小测试让线程 A 等待管道，线程 B 发起 fork。子进程只用预先准备的描述符写入一次并退出。父进程的 A 应只被唤醒一次，B 仍能继续。再交换调用者，验证实现没有把主线程写死为唯一能恢复的线程。

### pthread_atfork 由哪一层实现
r[redox.user.fork.hooks]

建议让 KMiri 直接解释 relibc 的回调代码，无需为 `pthread_atfork` 增加专用 shim。若解释器替库安排回调次序，测试就无法发现库自身的注册或遍历错误。

| 层次 | 需要负责的行为 |
| --- | --- |
| relibc | 保存进程级注册表，决定准备、父端和子端回调的顺序，调用用户提供的函数指针。 |
| KMiri | 解释函数指针调用，保持注册表、链表节点和指针在子进程中有效，恢复调用线程的栈与 TLS。 |
| Redox | 创建并调度子任务，建立父子独立的私有映射和可继承的文件描述符。内核无需识别回调名称或数量。 |

多线程 fork 通过后，再用单线程用例检查回调顺序，随后验证跨线程注册。当前 [`pthread_atfork`][fork-hooks] 将三类回调追加到线程局部链表，[`fork`][fork-libc] 正向遍历准备回调。新建子执行流也不会自动继承父线程的注册表。仅看见 `fork::child` 不能证明任何用户回调已执行。

按 [pthread_atfork 的顺序约定](https://man7.org/linux/man-pages/man3/pthread_atfork.3.html)，将注册表归属进程，在调用时取得稳定快照，释放注册表锁后执行回调。先注册 A，再注册 B，用预先打开的管道写入短标记，分别核对以下顺序。

| 位置 | 期望记录 | 能排除的问题 |
| --- | --- | --- |
| 复制前，调用线程 | `prepare B → prepare A` | 准备回调错误地按注册顺序运行 |
| 成功后，父进程 | `parent A → parent B` | 重复运行、遗漏或进入子分支 |
| 成功后，子进程 | `child A → child B` | 新 TLS 丢失注册表，或父子使用了同一条返回路径 |

只约束各分支内部的顺序，父子谁先得到调度都可以。再让线程 A 注册、线程 B 调用 fork，检查回调在 B 的上下文执行。最后注入创建失败，确认没有子任务或子回调，父端完成清理并保留错误码。这几项应独立记录，不能从管道输出推断通过。

[fork-audit]: https://github.com/KMiri-rs/redox-os/blob/21b126b9c29e3122cab2be4b4f4b983fd7b0242d/scripts/kmiri-case.py#L65-L85
[fork-build]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/kmiri/prepare.py#L60-L87
[fork-flow]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/shims/kmiri_user_flow.rs#L364-L391
[fork-hooks]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/src/header/pthread/mod.rs#L96-L166
[fork-kernel]: https://github.com/KMiri-rs/Redox/blob/a98d43ba3f39a7607cad38b1f34664ba38b4aa25/src/startup/memory/kmiri/user.rs#L160-L195
[fork-libc]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/src/header/unistd/mod.rs#L464-L479
[fork-locks]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/kmiri/transport.rs#L92-L108
[fork-pal]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/src/platform/redox/mod.rs#L491-L503
[fork-rt]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/redox-rt/src/proc.rs#L959-L995
[fork-runtime]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/kmiri/runtime.rs#L71-L100
[fork-stack]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/concurrency/thread.rs#L173-L203
[fork-start]: https://github.com/KMiri-rs/KMiri/blob/e38743844f18c1d3b2bb440095fa755318fd0c84/src/shims/kmiri_user_flow.rs#L564-L594
[pipe-library]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f6c5ce2c3cd9573019af15016c75a10eeabe6f3/user-programs/redox/original.rs#L279-L325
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

[split-run]: https://github.com/TongmingLAIC/KMiri-rs/blob/4dc3a9b090d16feffeac7eb3ab4f99949fb622ab/tool/rustc-frame/fork.sh
[split-copy]: https://github.com/KMiri-rs/KMiri/blob/58f66a7dfae57c31b012cd7b0da9e45160f11350/src/shims/kmiri_user_flow/fork.rs
[split-address]: https://github.com/KMiri-rs/KMiri/blob/58f66a7dfae57c31b012cd7b0da9e45160f11350/src/alloc_addresses/mod.rs#L1310-L1336

[local-clocks]: https://github.com/KMiri-rs/KMiri/blob/20ad88ad9384247aafded5dffeddea73a27bca79/src/concurrency/data_race.rs#L1564-L1678
[local-regression]: https://github.com/TongmingLAIC/KMiri-rs/blob/513a60dda44623a08ab5b12512d88d5f05b35262/tool/rustc-frame/fork.rs
