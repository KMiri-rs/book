# 用户程序写成 Rust 函数

| | |
|---|---|
| 状态 | 已实现。解释器 [#310][pr310]、[#311][pr311]、[#312][pr312]，程序和库在总仓 [#487][pr487]、[#488][pr488] |
| 代码版本 | 解释器 [ab743c1][flow]，总仓 [06b8b2f][programs] |
| 取代 | 用 TOML 写的步骤文件 |

**一句话**：KMiri 只解释 Rust，不执行机器码。要让用户程序触发内核里的路径，就把用户程序也写成 Rust 函数，由同一个解释器执行；同一份源码还能编成真的可执行文件，在 QEMU 里的原生内核上跑，用来核对。

## 动机
r[uprog.motivation]

KMiri 解释执行内核的 MIR（Rust 编译器的中间代码），查内核里的未定义行为（UB）。很多内核代码只有用户程序能触发：系统调用、缺页、信号、几个进程抢同一份资源。所以 KMiri 需要用户程序。

但用户程序是编译好的机器码，KMiri 不执行机器码。它需要另一种写法来表达「用户程序接下来做什么」。

内核这一侧的要求是：它看到的必须和真的用户程序一样。系统调用、缺页和中断都从真实入口进来，进程、文件、地址空间都由内核自己管。

## 问题
r[uprog.problem]

第一版用 TOML 文件写「步骤」，一步是一次系统调用或一次用户内存读写。下面是一个 fork 程序里的三步：

```toml
[[step]]   # fork(): the child takes the steps of `worker`
nr = 57
name = "pid"
child = "worker"
expect = ">0"

[[step]]   # read(rfd, buf + 0x100, 5): blocks until the child has written
nr = 0
args = ["$rfd", "$buf+0x100", "5"]
expect = "5"

[[step]]
check = "$buf+0x100"
data = "child"
```

真实的测试程序要计算、判断、循环，步骤文件就一点点长出了自己的语言：变量（`$name`）、表达式、比较（`expect`）、跳转（`label`、`then`、`else`）、子进程表、信号处理函数表。它有四个毛病：

1. **没有定义清楚的语义。** 每加一种写法，都要另外规定它是什么意思。这些规定只存在于解释器的实现里。
2. **没有类型，写错了跑到才知道。** 启动一次完整内核要好几分钟，才走到写错的那一步。
3. **有的程序写不出来。** 两个线程只靠一块用户内存同步（一个写标志，一个自旋等它），中间没有系统调用，步骤文件无法表达。解析内核返回的结构也很难写。
4. **没法直接核对。** 要确认步骤和原来的测试等价，得另写一份 C 程序在原生内核上跑，而两份可能写得不一样。

## 设计
r[uprog.design]

### 写出来是什么样
r[uprog.design.example]

同一个 fork 程序，[新写法][fork-rs]是这样的（省略了常量定义，和子进程里核对 `getppid` 的一行）：

```rust
#![forbid(unsafe_code)]
use kmiri_user::*;

pub fn main() {
    let mut m = User::new(0x1000);             // mmap 一页用户内存
    let word = m.bytes(b"empty");
    let fds = m.room::<i32>(2);
    assert_eq!(syscall(PIPE2, &[fds.0, 0]), 0);
    let [reader, writer] = [fds.load(), fds.at(1).load()].map(|fd| ok(fd as isize));

    let child = fork(move || {                 // 子进程做什么
        word.put(b"child");                    // 写自己那份内存
        assert_eq!(syscall(WRITE, &[writer, word.0, 5]), 5);
        3                                      // 退出码
    });
    assert!(child > 0);

    let got = m.room::<u8>(5);
    assert_eq!(syscall(READ, &[reader, got.0, 5]), 5);
    assert!(got.holds(b"child"));
    assert!(word.holds(b"empty"));             // 父进程的内存没有变
    let status = m.value(-1i32);
    assert_eq!(syscall(WAIT4, &[child as usize, status.0, 0, 0]), child);
    assert_eq!(status.load(), 3 << 8);
    exit_group(0)
}
```

变量、判断、循环、断言都是普通 Rust，不需要另外定义。对外只有三类操作：发系统调用、读写用户内存、说明子进程（线程、信号处理函数）从哪个函数开始。完整源文件 38 行；旧写法的[步骤文件][fork-toml] 85 行，另要一份 44 行的 [C 程序][fork-c]供原生运行。

### 谁来执行
r[uprog.design.flow]

用户函数和内核一起编译、链接，由同一个解释器执行。每个用户线程有一条自己的**用户执行流**：一个独立的 Rust 调用栈，内核看不见，也切换不到。

内核原来要返回用户态的地方，移植层调用原语 `user_step`。之后：

1. KMiri 在这个 CPU 上接着跑那条用户执行流。
2. 它一直跑到需要内核为止：发系统调用、缺页，或者来了中断。这时它停在原地，栈和局部变量都留着。
3. `user_step` 返回，告诉内核为什么进来。内核照常处理。
4. 内核再调 `user_step`，用户函数从停下的地方接着走。

内核和用户程序之间只传两样东西：**从哪接着跑**（程序位置、栈、线程指针、返回值），**为什么进来**（系统调用编号和参数，或缺页地址，或哪种中断）。没有寄存器。格式见[用户程序](../core-design/kernel-interface-semantics.md#r-ifs.user)。

### 程序位置代表什么
r[uprog.design.pc]

真机上，内核保存用户程序的程序计数器 `pc`，fork 时复制它，发信号时改写它。内核的这些代码也是要查的对象，不能改。所以 KMiri 也给内核一个 `pc`，只是含义不同：**用户执行流每停一次，KMiri 发一个从不重复的号码，`pc` 就是这个号码对应的地址。**

内核对 `pc` 做的事，KMiri 都认得出：

| 内核做的 | KMiri 的理解 |
|---|---|
| 原样还回来 | 从那次停下的地方接着跑 |
| 往回退一条指令（重做被打断的系统调用） | 同一个系统调用再发一次 |
| 复制给另一个任务（fork、建线程） | 那个任务从登记的子函数开始 |
| 改成信号处理函数的地址 | 在被打断的程序之上运行处理函数 |
| 改成新程序的入口（execve） | 从新程序的 `main` 开始，旧程序作废 |

号码不重复是必要的：循环里同一行 `fork` 执行三次，三个子进程可能都很晚才第一次运行，靠号码才分得清各自是哪一次 fork 造出来的。

### 子进程怎样得到父进程的变量
r[uprog.design.fork]

真的 fork 把整个进程复制一份，同一个函数返回两次。KMiri 不复制执行到一半的函数，而是要求把子进程要做的事写成一个闭包。闭包用到的变量，在 fork 那一刻按值复制进去，之后父子各改各的，和真的 fork 一样。库要求闭包是 `Copy + 'static`，所以会让父子共用同一份数据的东西（借用、锁、`Arc`）编译就不通过。

用户内存不归这里管：它由内核自己按写时复制处理，这正是要测的代码。

线程的写法相同，换成 `spawn`。线程之间要共享的数据放在用户内存里，用原子读写同步。

### 局部变量不是用户内存
r[uprog.design.memory]

Rust 局部变量放在 KMiri 单独留出的内存里，没有任何页表映射它。用户内存是内核给这个进程映射的那些页，只能用 `UPtr` 的 `load`、`store` 等方法访问，每次访问都按用户态权限查页表。这样分开有三个作用：

- **每次用户内存访问都有明确的停下位置。** 缺页时，执行流就停在这次访问上；内核补好页之后只重做这一次，前面的 Rust 代码不会重跑。
- **不会误把局部变量交给内核。** 传给系统调用的地址只能来自用户内存。硬把局部变量的地址传进去，内核会当成没有映射的地址。
- **程序碰不到内核。** 用户执行流去读写内核的对象，KMiri 会停下并说明是程序写错了。

### 程序的错和内核的错分开报
r[uprog.design.errors]

用户程序的断言失败、恐慌、越界，标题是 `user program error`，不是 `Undefined Behavior`。断言失败时要对照原生运行才知道是谁错：可能是程序写错，也可能是内核返回了不对的结果。

用户程序碰用户内存，仍然参与数据竞争检查。内核用普通读写去碰同一块内存，又没有同步，会报内核的数据竞争；两个用户线程互相抢写不报，因为那是用户程序自己的事，不影响内核。

### 同一份源码跑原生
r[uprog.design.native]

库 [`kmiri-user`][lib] 有两个后端。在 KMiri 下，它调用解释器提供的六个函数（发系统调用、登记子函数、取函数地址，读、写、比较交换用户内存）。编成原生程序时，它用真的系统调用指令和内存读写，`fork` 就是真 fork 后在子进程里调用那个闭包。

程序作者只写安全 Rust，看不到这层差别。于是可以拿同一份源码在 QEMU 里的原生内核上跑，逐个比较系统调用的编号、参数和返回值。

那六个函数只给用户程序用，不算在给内核的 35 个原语里。两边互相调用对方的，都会报错。

## 替代方案
r[uprog.alternatives]

| 方案 | 好处 | 为什么没选 |
|---|---|---|
| 解释机器码（加一个 CPU 模拟器） | 用户程序一字不改 | 要为每种处理器做一个模拟器，并和 MIR 解释器同步内存、缺页和中断。查的是内核，这部分投入不增加能查的 UB |
| 用户程序在宿主机上直接跑 | 快 | 执行先后不受种子控制，结果不能重放；KMiri 也看不到它读写了什么，查不了它和内核之间的竞争 |
| 复制整个栈，做出真的 fork | 写法最自然，不用闭包 | 栈上的变量换了地址，指向它们的引用全要改写。为了少写一个闭包，不值得 |
| 写成 `async fn`，每个系统调用 `.await` | 解释器几乎不用改 | 处处要写 `.await`，而且用户代码会跑在内核的栈上，隔不开 |
| 保留步骤文件，加上类型检查 | 改动最小 | 只解决第 2 个毛病，其余三个还在 |

## 代价和限制
r[uprog.limits]

- **原来的测试要改写。** C 或 C++ 的测试要转成 Rust。转写可能出错，所以每份都要在原生内核上和原程序比系统调用。比对只能证明系统调用一致，断言有没有放松仍要对着原来的代码看。
- **用户程序自己的指令查不了。** 库函数、动态链接、用户态的内存错误都不在范围内。这里查的是内核。
- **依赖机器码细节的测试转不了**，例如在指令里下断点的调试器，或读写被跟踪进程寄存器的 `ptrace` 测试。
- **信号处理函数不能带捕获的变量。** 它要和主程序交换数据，就用固定地址的用户内存。
- **每条执行流占 64 KiB 栈**，在机器描述里留出。进程退出时解释器并不知道，它的栈要等同一个上下文号再用，或到关机时才收回。
- **停下的总次数有上限**，约 1,700 万次系统调用、缺页和中断，来自号码占用的地址范围。超过时报 `unsupported operation`。
- **用户程序和内核用同一个编译器版本编译**，换工具链时要一起换。

## 验证
r[uprog.validation]

| 要确认的 | 怎么确认 | 结果 |
|---|---|---|
| 机制本身对 | 解释器自测 `user-flow-*`：fork、信号、不经系统调用返回的处理函数、中断、共享内存的线程、缺页，以及每一种程序错误 | [18 条][pr310]，另有[注入位置和切核两条][pr311]，全过 |
| 内核不用改 | 看接入时改了哪些文件 | 星绽只改构建工具（`osdk`），DragonOS 只改 `tools/kmiri`，Tock 只改 KMiri 的板子目录和依赖清单 |
| 转写和原来的测试等价 | 47 个测试和原程序逐个系统调用比较，包括参数指向的内存 | [一致][pr488]，和原来不同或省去的断言在程序里注明 |
| 在 KMiri 下能用 | 47 个测试在完整内核里跑 | [32 个跑完，15 个停在 DragonOS 已经上报过的缺陷][pr488]，没有误报 |

旧的步骤文件目前还能用，等所有程序转完后删除。

[pr310]: https://github.com/KMiri-rs/KMiri/pull/310
[pr311]: https://github.com/KMiri-rs/KMiri/pull/311
[pr312]: https://github.com/KMiri-rs/KMiri/pull/312
[pr487]: https://github.com/TongmingLAIC/KMiri-rs/pull/487
[pr488]: https://github.com/TongmingLAIC/KMiri-rs/pull/488
[flow]: https://github.com/KMiri-rs/KMiri/blob/ab743c1f503394bb6fb6aa5d420d9965078e918f/src/shims/kmiri_user_flow.rs
[programs]: https://github.com/TongmingLAIC/KMiri-rs/tree/06b8b2f0647f635fa5105b1406594a05e06dfb01/user-programs
[lib]: https://github.com/TongmingLAIC/KMiri-rs/tree/06b8b2f0647f635fa5105b1406594a05e06dfb01/user-programs/kmiri-user
[fork-rs]: https://github.com/TongmingLAIC/KMiri-rs/blob/06b8b2f0647f635fa5105b1406594a05e06dfb01/user-programs/asterinas/user_fork.rs
[fork-toml]: https://github.com/TongmingLAIC/KMiri-rs/blob/06b8b2f0647f635fa5105b1406594a05e06dfb01/tests/asterinas-user-fork/init.steps.toml
[fork-c]: https://github.com/TongmingLAIC/KMiri-rs/blob/06b8b2f0647f635fa5105b1406594a05e06dfb01/tests/asterinas-user-fork/init.c
