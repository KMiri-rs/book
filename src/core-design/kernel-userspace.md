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

[运行器的 16 个测试 ID](../appendix/redox-userspace-support.md#r-redox.user.library.coverage)中有 **14 个 L1（9 项手写 Rust + 5 项 Phase 0 `c2rust` 试点）和 1 个 raw-ABI**。此外，`relibc/pthread/thread_fork` 的两轮运行已通过，等价性等级仍为 `pending`。它属于[默认清单之外的扩展用例](../appendix/redox.md#r-redox.coverage.system)。嵌套调用和主线程发起 fork 属于补充回归，未增加上游测试数。

## 解释 relibc 的路线图与逐例进度
r[kernel-userspace.relibc]

这一节跟踪[用户态阶段 3](#r-kernel-userspace.roadmap)。以 [relibc 的 Redox 默认测试清单][lib-manifest]为基准，324 个二进制路径按 `source` 去重后有 **316 项，13 项 L1（8 项手写 Rust + 5 项 `c2rust`），14 项有相关能力的证据，6 项 `not-applicable`，283 项待接入**（详见 [Phase 0 适配记录](../kernel-userspace-redesign/phase0.md#r-userspace-redesign.phase0.overview)）。原始 C/C++ 程序运行数为 0。下文的短 ID 相对 `relibc/`，例如 `unistd/write` 对应运行器的 `relibc/unistd/write`。

| 下一步按什么顺序推进 | 可复用的能力 | 完成这一组前要检查什么 |
| --- | --- | --- |
| 1．完成进程创建的剩余验证 | 栈快照、工作线程、正 PID 等待和退出已通过定向复测 | 先审查清单外的 `pthread/thread_fork`，再用 `unistd/fork` 核对原始回调。随后补 `waitpid` 的多种退出码 |
| 2．扩大线程与同步覆盖 | 已有创建、join、信号掩码和定时唤醒路径 | 从 `pthread/main`、`pthread/init` 到 TLS 析构、锁、超时和分离线程，分别核对返回值和资源寿命 |
| 3．复用文件、内存和时钟路径 | 在线 RedoxFS、用户缓冲区、匿名映射和时钟转换 | 分别接入目录相对路径、更多映射参数、短读写和时钟接口。保留每个错误分支 |
| 4．扩展库内计算、格式化及运行环境 | 已能调用库内 Rust 函数和部分 stdio | 逐项核对数值、字节、区域设置和输出。依赖环境变量、终端或外部数据的用例先提供相应输入 |
| 5．补齐其他系统服务 | 可复用系统调用、调度和 scheme 交接 | 按需接入信号投递、进程组、程序加载、网络和设备。执行完整场景后再评定等级 |

这是后续接入顺序。各组可以共用基础能力，单项是否完成取决于自身的判据。例如 `mmap` 已打印页大小，仍需单独选择并验收 `unistd/getpagesize`。

### 已进入原始库路径的测例
r[kernel-userspace.relibc.verified]

下表逐项列出[运行器][lib-runner]已评为 L1 的 relibc 测试。源码列指向 Rust 翻译入口，后面的清单逐项链接上游源码。文件类测试同时运行 RedoxFS 服务。表中的附加检查用来定位适配错误，不扩大上游测试的覆盖范围。

| ID 与翻译入口 | 已执行的库路径和实际检查 | 支持边界 |
| --- | --- | --- |
| [`unistd/write`][write-rs] | 由 `unistd::write` 输出 13 字节。关闭后再写得到 -1 和 EBADF | 关闭由直接 syscall 完成，见[一次往返](#r-kernel-userspace.write) |
| [`time/gettimeofday`][lib-time] | 经 Redox 后端取得实时时间，返回 0，检查非负秒、微秒范围及 printf 输出 | 没有验收时区或设置时钟 |
| [`sys_mman/mmap`][lib-map] | 核对 4096 字节页、固定地址映射、读写、madvise、解除中间页后两侧内容及进度输出 | 保留平台的 madvise 提示，未证明内核实施了内存建议策略 |
| [`fcntl/create`][lib-file] | 经 creat、可变参数 open 和 Redox openat 创建文件，写 13 字节，重新打开并核对内容与 EOF | 使用测试提供的根目录和文件表 |
| [`unistd/fsync`][lib-file] | 重建上游空文件，读写打开，fsync 和 close 均成功，重开确认 EOF | 使用内存盘，未验证断电持久性 |
| [`unistd/ftruncate`][lib-file] | 同时检查按描述符和按路径截断，读回 100 个零字节，尾部哨兵不变，随后 EOF。只读描述符返回 EBADF | 覆盖[元数据对齐回归](../appendix/redox.md#r-redox.ub.fs-meta) |
| [`unistd/dup`][lib-file] | 自动分配 fd 4、5，验证共享偏移、关闭原描述符后的读取、dup2 重定向、刷新及文件读回 | 同号的引导能力复制不能充当被测调用 |
| [`unistd/pipe`][lib-pipe] | 父子从同一 fork 返回，关闭各自不用的一端。子写 12 字节，父读消息及 EOF，检查私有页和共享页 | 上游未等待子 PID，waitpid 另验 |
| `string/strlen`（`c2rust`） | `strlen`/`strnlen`/`strnlen_s` 9 组边界检查与 `printf` 输出逐字节比对；10 个外部符号 100% 静态绑定，禁止命中 `puts`/`_exit` | Phase 0 `c2rust` 转译试点，经 `c2mir/string_strlen.rs` 入口运行 |
| `stdio/sprintf`（`c2rust`） | `sprintf`（68 字节）、`memset`、`snprintf`（截断至 10 字节返回 86）与 `puts` 输出比对；10 个外部符号静态绑定 | Phase 0 `c2rust` 转译试点，覆盖可变参数直连与禁入失败分支 |
| `sys_mman/posix_madvise`（`c2rust`） | `getpagesize` + 匿名 `mmap` + 5 有效建议返回 0 + 5 无效建议返回 `EINVAL` + `munmap`；禁止命中 `__assert_fail` | 由部分证据升级为 L1，验证 `SYS_FMAP`/`SYS_FUNMAP` 双调用 |
| `fcntl/fcntl`（`c2rust`） | 在线 RedoxFS 上 `creat`/`open`/`fcntl(F_DUPFD, 0)`/`printf`/`close`；10 个外部符号静态绑定，禁止命中 `fprintf`/`_exit` | 首次暴露并推动修复 `relibc` `fcntl` 可变参数 UB（[UB #08](../appendix/redox.md#r-redox.ub.fcntl-vaarg)） |
| `sys_uio/basic`（`c2rust`） | `pipe` + 3 段 `iovec` `writev`/`readv` + `memcmp` + 4 次非法 `iovcnt`（`-1`、`IOV_MAX + 1`）检查 `errno == EINVAL` | 覆盖多缓冲读写与错误 `errno` 路径，验证 `SYS_WRITE`/`SYS_READ` |

**怎样对齐运行器和上游数量。** 运行器的 16 个 ID 包括上述 13 项（8 项手写 + 5 项 `c2rust`）以及下面 3 项。后者各自有独立的统计口径。

| 其他运行器 ID | 状态 | 计数依据 |
| --- | --- | --- |
| [`relibc/pthread/thread_fork`][worker-c] | 原始库两轮通过，等级 pending | 4 个工作线程各循环 3 次，两轮共 24 次子进程回收、24 次休眠、8 次 join。源文件未被默认清单选中，[另行记录](../appendix/redox-userspace-support/fork.md#r-redox.user.fork.worker.futex) |
| [`os-test/basic/time/clock_gettime`][lib-clock] | L1 | 经 relibc 调用单调时钟，时钟 ID 为 4，核对秒、纳秒和系统调用返回。归入 Sortix，因此跨套件共 14 项 L1 |
| [`acid/efault`][lib-raw] | raw-abi | 直接传入非法地址，内核返回 EFAULT。没有调用 relibc |

### 已有部分证据，仍需独立验收的用例
r[kernel-userspace.relibc.gaps]

**同名入口尤其容易误计。** `./kmiri.sh program` 可选择的[嵌套调用回归][lib-nested]也叫 `relibc/unistd/fork`。它验证栈、堆、指针和 errno 的隔离。[主线程回归][lib-main]叫 `relibc/pthread/main_fork`，验证阻塞读者、状态 7、重复等待 ECHILD 和 join 返回 42。这两项均经过原始库和内核，均未纳入单项运行器的 11 个 ID。

| 上游 ID | 已有的证据 | 尚缺的上游判据或入口 |
| --- | --- | --- |
| `unistd/fork` | 嵌套调用和管道都从同一调用点返回 | [原测试][lib-hooks]注册 pthread_atfork 并输出 prepare、child、parent，父回调休眠。还要用扩展用例验证[多组回调和失败路径](../appendix/redox-userspace-support/fork.md#r-redox.user.fork.hooks) |
| `waitpid` | 主线程回归已回收正 PID 并检查状态 | 按上游分别以成功、失败、42、255 退出，核对 WIFEXITED 和 WEXITSTATUS |
| `waitpid_multiple` | 工作线程能等待各自的子 PID | 多子进程和不同进程组的选择规则、等待任意子进程及 WNOHANG |
| `kill-waitpid` | 已能等待正常退出 | SIGTERM 导致的退出、WIFSIGNALED 和 WTERMSIG |
| `pthread/main` | 工作线程用例已执行 create 和 join | 保留启动输出、空参数和空返回值断言 |
| `pthread/init` | 工作线程具备独立 TLS，启动时使用锁 | 验证上游的锁初始化和 TLS 计数，汇合后主线程仍为 100 |
| `pthread/tls` | 调用线程的 TLS 能隔离和继承 | 单独执行 key 析构及重复设置，按 PTHREAD_DESTRUCTOR_ITERATIONS 核对次数 |
| `pthread/exit` | 已有正常结束和 join 清理 | 分离线程后主线程调用 pthread_exit 的路径 |
| `unistd/sleep` | 工作线程循环内的 usleep 已返回 0 | 按原参数检查 sleep、信号处理设置、usleep 和 nanosleep |
| `unistd/getpagesize` | 映射用例调用同一函数 | 单独核对页大小输出 |
| `stdlib/rand` | 映射用例使用 rand | 验证未显式设种子的输出和重复设置相同种子后的序列 |
| `time/time` | 已分别取过实时时间和单调时钟 | 还要核对原用例的 clock_getres、timespec_get 等调用 |
| `fcntl/open` | 文件用例经 open 打开并读回 | O_CLOEXEC 和执行新程序前后的描述符状态 |
| `fcntl/openat` | 文件后端调用过 Redox openat | 从上游的目录流取得描述符，按目录相对路径操作 |

### 按上游 ID 查支持程度
r[kernel-userspace.relibc.inventory]

下面按主要依赖折叠展示，组别用于安排工作。**L1** 表示该测试已完整翻译并通过审查。**部分证据**表示上表列出的相关能力在其他用例中已有证据。**待接入**表示尚无对应 ID 的独立运行记录。后两者均不计为通过，也不表示相应函数一定不能执行。判据列取自上游默认 `run` 规则，200 项比对输出，116 项仅查退出状态。两类都要保留程序内部断言。

<details>
<summary>进程创建、管道和等待（5 项）</summary>

| ID 与上游源码 | 判据 | 支持程度 |
| --- | --- | --- |
| [`kill-waitpid`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/kill-waitpid.c) | 退出 | 部分证据 |
| [`unistd/fork`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/fork.c) | 输出 | 部分证据 |
| [`unistd/pipe`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/pipe.c) | 输出 | L1 |
| [`waitpid`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/waitpid.c) | 退出 | 部分证据 |
| [`waitpid_multiple`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/waitpid_multiple.c) | 退出 | 部分证据 |

</details>

<details>
<summary>线程、同步和休眠（17 项）</summary>

| ID 与上游源码 | 判据 | 支持程度 |
| --- | --- | --- |
| [`pthread/barrier`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pthread/barrier.c) | 退出 | 待接入 |
| [`pthread/cleanup`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pthread/cleanup.c) | 退出 | 待接入 |
| [`pthread/exit`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pthread/exit.c) | 退出 | 部分证据 |
| [`pthread/extjoin`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pthread/extjoin.c) | 退出 | 待接入 |
| [`pthread/init`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pthread/init.c) | 输出 | 部分证据 |
| [`pthread/init_cpp`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pthread/init.cpp) | 输出 | not-applicable |
| [`pthread/main`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pthread/main.c) | 退出 | 部分证据 |
| [`pthread/mutex_recursive`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pthread/mutex_recursive.c) | 退出 | 待接入 |
| [`pthread/once`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pthread/once.c) | 退出 | 待接入 |
| [`pthread/rwlock_randtest`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pthread/rwlock_randtest.c) | 退出 | 待接入 |
| [`pthread/rwlock_trylock`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pthread/rwlock_trylock.c) | 退出 | 待接入 |
| [`pthread/timedwait`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pthread/timedwait.c) | 退出 | 待接入 |
| [`pthread/timeout`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pthread/timeout.c) | 退出 | 待接入 |
| [`pthread/tls`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pthread/tls.c) | 退出 | 部分证据 |
| [`semaphore/lock`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/semaphore/lock.c) | 输出 | 待接入 |
| [`tls`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/tls.c) | 输出 | 待接入 |
| [`unistd/sleep`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/sleep.c) | 输出 | 部分证据 |

</details>

<details>
<summary>文件和目录（34 项）</summary>

| ID 与上游源码 | 判据 | 支持程度 |
| --- | --- | --- |
| [`dirent/fdopendir`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/dirent/fdopendir.c) | 输出 | 待接入 |
| [`dirent/main`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/dirent/main.c) | 退出 | 待接入 |
| [`dirent/posix_getdents`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/dirent/posix_getdents.c) | 退出 | 待接入 |
| [`dirent/scandir`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/dirent/scandir.c) | 输出 | 待接入 |
| [`fcntl/create`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/fcntl/create.c) | 输出 | L1 |
| [`fcntl/fcntl`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/fcntl/fcntl.c) | 输出 | L1（c2rust） |
| [`fcntl/open`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/fcntl/open.c) | 输出 | 部分证据 |
| [`fcntl/openat`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/fcntl/openat.c) | 输出 | 部分证据 |
| [`fcntl/posix_fallocate`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/fcntl/posix_fallocate.c) | 输出 | 待接入 |
| [`glob`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/glob.c) | 输出 | 待接入 |
| [`mknod`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/mknod.c) | 输出 | 待接入 |
| [`mknodat`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/mknodat.c) | 输出 | 待接入 |
| [`redox_ring_ramfs`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/redox_ring_ramfs.c) | 退出 | 待接入 |
| [`sys_stat/chmod`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_stat/chmod.c) | 输出 | 待接入 |
| [`sys_stat/fstatat`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_stat/fstatat.c) | 输出 | 待接入 |
| [`sys_stat/lstat`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_stat/lstat.c) | 输出 | 待接入 |
| [`sys_stat/stat`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_stat/stat.c) | 退出 | 待接入 |
| [`sys_stat/umask`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_stat/umask.c) | 输出 | 待接入 |
| [`sys_stat/utimensat`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_stat/utimensat.c) | 输出 | 待接入 |
| [`sys_statvfs/statvfs`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_statvfs/statvfs.c) | 退出 | 待接入 |
| [`sys_time/utimes`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_time/utimes.c) | 退出 | 待接入 |
| [`sys_uio/basic`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_uio/basic.c) | 输出 | L1（c2rust） |
| [`unistd/access`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/access.c) | 输出 | 待接入 |
| [`unistd/chdir`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/chdir.c) | 退出 | 待接入 |
| [`unistd/dup`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/dup.c) | 输出 | L1 |
| [`unistd/fchdir`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/fchdir.c) | 输出 | 待接入 |
| [`unistd/fsync`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/fsync.c) | 输出 | L1 |
| [`unistd/ftruncate`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/ftruncate.c) | 输出 | L1 |
| [`unistd/getcwd`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/getcwd.c) | 退出 | 待接入 |
| [`unistd/pathconf`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/pathconf.c) | 退出 | 待接入 |
| [`unistd/readlinkat`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/readlinkat.c) | 输出 | 待接入 |
| [`unistd/rmdir`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/rmdir.c) | 输出 | 待接入 |
| [`unistd/symlinkat`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/symlinkat.c) | 输出 | 待接入 |
| [`unistd/write`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/write.c) | 输出 | L1 |

</details>

<details>
<summary>页映射、分配和时钟（23 项）</summary>

| ID 与上游源码 | 判据 | 支持程度 |
| --- | --- | --- |
| [`alloca`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/alloca.c) | 输出 | 待接入 |
| [`malloc/usable_size`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/malloc/usable_size.c) | 输出 | 待接入 |
| [`sys_mman/mmap`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_mman/mmap.c) | 退出 | L1 |
| [`sys_mman/posix_madvise`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_mman/posix_madvise.c) | 退出 | L1（c2rust） |
| [`sys_resource/constants`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_resource/constants.c) | 退出 | 待接入 |
| [`sys_shm/shm`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_shm/shm.c) | 输出 | 待接入 |
| [`time/asctime`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/time/asctime.c) | 输出 | 待接入 |
| [`time/constants`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/time/constants.c) | 输出 | 待接入 |
| [`time/gettimeofday`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/time/gettimeofday.c) | 退出 | L1 |
| [`time/gmtime`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/time/gmtime.c) | 输出 | 待接入 |
| [`time/localtime`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/time/localtime.c) | 输出 | 待接入 |
| [`time/localtime_r`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/time/localtime_r.c) | 输出 | 待接入 |
| [`time/macros`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/time/macros.c) | 输出 | 待接入 |
| [`time/mktime`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/time/mktime.c) | 输出 | 待接入 |
| [`time/strftime`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/time/strftime.c) | 输出 | 待接入 |
| [`time/strptime`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/time/strptime.c) | 输出 | 待接入 |
| [`time/time`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/time/time.c) | 输出 | 部分证据 |
| [`time/timegm`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/time/timegm.c) | 输出 | 待接入 |
| [`time/timer`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/time/timer.c) | 输出 | 待接入 |
| [`time/timerfd`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/time/timerfd.c) | 输出 | 待接入 |
| [`time/tzset`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/time/tzset.c) | 输出 | 待接入 |
| [`unistd/brk`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/brk.c) | 输出 | 待接入 |
| [`unistd/getpagesize`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/getpagesize.c) | 退出 | 部分证据 |

</details>

<details>
<summary>标准 I/O 和宽字符（59 项）</summary>

| ID 与上游源码 | 判据 | 支持程度 |
| --- | --- | --- |
| [`stdio/all`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/all.c) | 输出 | 待接入 |
| [`stdio/buffer`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/buffer.c) | 输出 | 待接入 |
| [`stdio/ctermid`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/ctermid.c) | 退出 | 待接入 |
| [`stdio/dprintf`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/dprintf.c) | 输出 | 待接入 |
| [`stdio/fgets`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/fgets.c) | 输出 | 待接入 |
| [`stdio/fputs`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/fputs.c) | 输出 | 待接入 |
| [`stdio/fread`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/fread.c) | 输出 | 待接入 |
| [`stdio/freopen`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/freopen.c) | 输出 | 待接入 |
| [`stdio/fscanf`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/fscanf.c) | 输出 | 待接入 |
| [`stdio/fscanf_offby1`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/fscanf_offby1.c) | 输出 | 待接入 |
| [`stdio/fseek`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/fseek.c) | 输出 | 待接入 |
| [`stdio/fwrite`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/fwrite.c) | 输出 | 待接入 |
| [`stdio/getc_unget`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/getc_unget.c) | 输出 | 待接入 |
| [`stdio/getline`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/getline.c) | 输出 | 待接入 |
| [`stdio/mutex`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/mutex.c) | 输出 | 待接入 |
| [`stdio/popen`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/popen.c) | 输出 | 待接入 |
| [`stdio/printf`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/printf.c) | 输出 | 待接入 |
| [`stdio/printf_neg_pad`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/printf_neg_pad.c) | 输出 | 待接入 |
| [`stdio/printf_space_pad`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/printf_space_pad.c) | 输出 | 待接入 |
| [`stdio/putc_unlocked`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/putc_unlocked.c) | 输出 | 待接入 |
| [`stdio/rename`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/rename.c) | 输出 | 待接入 |
| [`stdio/renameat`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/renameat.c) | 输出 | 待接入 |
| [`stdio/scanf`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/scanf.c) | 输出 | 待接入 |
| [`stdio/setvbuf`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/setvbuf.c) | 输出 | 待接入 |
| [`stdio/sprintf`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/sprintf.c) | 输出 | L1（c2rust） |
| [`stdio/tempnam`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/tempnam.c) | 退出 | 待接入 |
| [`stdio/tmpnam`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/tmpnam.c) | 退出 | 待接入 |
| [`stdio/ungetc_ftell`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/ungetc_ftell.c) | 输出 | 待接入 |
| [`stdio/ungetc_multiple`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdio/ungetc_multiple.c) | 输出 | 待接入 |
| [`wchar/fgetwc`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/fgetwc.c) | 输出 | 待接入 |
| [`wchar/fwide`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/fwide.c) | 输出 | 待接入 |
| [`wchar/mbrtowc`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/mbrtowc.c) | 输出 | 待接入 |
| [`wchar/mbsrtowcs`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/mbsrtowcs.c) | 输出 | 待接入 |
| [`wchar/printf-on-wchars`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/printf-on-wchars.c) | 输出 | 待接入 |
| [`wchar/putwchar`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/putwchar.c) | 输出 | 待接入 |
| [`wchar/ungetwc`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/ungetwc.c) | 输出 | 待接入 |
| [`wchar/wcpcpy`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcpcpy.c) | 输出 | 待接入 |
| [`wchar/wcpncpy`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcpncpy.c) | 输出 | 待接入 |
| [`wchar/wcrtomb`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcrtomb.c) | 输出 | 待接入 |
| [`wchar/wcscasecmp`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcscasecmp.c) | 输出 | 待接入 |
| [`wchar/wcschr`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcschr.c) | 输出 | 待接入 |
| [`wchar/wcscspn`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcscspn.c) | 输出 | 待接入 |
| [`wchar/wcsdup`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcsdup.c) | 输出 | 待接入 |
| [`wchar/wcsncasecmp`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcsncasecmp.c) | 输出 | 待接入 |
| [`wchar/wcsnlen`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcsnlen.c) | 输出 | 待接入 |
| [`wchar/wcsnrtombs`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcsnrtombs.c) | 输出 | 待接入 |
| [`wchar/wcsrchr`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcsrchr.c) | 输出 | 待接入 |
| [`wchar/wcsrtombs`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcsrtombs.c) | 输出 | 待接入 |
| [`wchar/wcsstr`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcsstr.c) | 输出 | 待接入 |
| [`wchar/wcstod`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcstod.c) | 输出 | 待接入 |
| [`wchar/wcstoimax`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcstoimax.c) | 输出 | 待接入 |
| [`wchar/wcstok`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcstok.c) | 输出 | 待接入 |
| [`wchar/wcstol`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcstol.c) | 输出 | 待接入 |
| [`wchar/wcstoumax`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcstoumax.c) | 输出 | 待接入 |
| [`wchar/wcswidth`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wcswidth.c) | 输出 | 待接入 |
| [`wchar/wprintf`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wprintf.c) | 输出 | 待接入 |
| [`wchar/wscanf`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wchar/wscanf.c) | 输出 | 待接入 |
| [`wctype/towlower`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wctype/towlower.c) | 输出 | 待接入 |
| [`wctype/towupper`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/wctype/towupper.c) | 输出 | 待接入 |

</details>

<details>
<summary>字符串、数值和其他库函数（55 项）</summary>

| ID 与上游源码 | 判据 | 支持程度 |
| --- | --- | --- |
| [`crypt/blowfish`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/crypt/blowfish.c) | 输出 | 待接入 |
| [`crypt/md5`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/crypt/md5.c) | 输出 | 待接入 |
| [`crypt/pbkdf2`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/crypt/pbkdf2.c) | 输出 | 待接入 |
| [`crypt/scrypt`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/crypt/scrypt.c) | 输出 | 待接入 |
| [`crypt/sha256`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/crypt/sha256.c) | 输出 | 待接入 |
| [`crypt/sha512`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/crypt/sha512.c) | 输出 | 待接入 |
| [`ctype`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/ctype.c) | 输出 | 待接入 |
| [`endian`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/endian.c) | 输出 | 待接入 |
| [`fnmatch`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/fnmatch.c) | 输出 | 待接入 |
| [`libgen`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/libgen.c) | 输出 | 待接入 |
| [`locale/duplocale`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/locale/duplocale.c) | 输出 | 待接入 |
| [`locale/newlocale`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/locale/newlocale.c) | 输出 | 待接入 |
| [`locale/setlocale`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/locale/setlocale.c) | 输出 | 待接入 |
| [`math`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/math.c) | 输出 | 待接入 |
| [`regex`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/regex.c) | 输出 | 待接入 |
| [`stdlib/a64l`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/a64l.c) | 输出 | 待接入 |
| [`stdlib/alloc`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/alloc.c) | 输出 | 待接入 |
| [`stdlib/atof`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/atof.c) | 输出 | 待接入 |
| [`stdlib/atoi`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/atoi.c) | 输出 | 待接入 |
| [`stdlib/bsearch`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/bsearch.c) | 退出 | 待接入 |
| [`stdlib/div`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/div.c) | 输出 | 待接入 |
| [`stdlib/env`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/env.c) | 输出 | 待接入 |
| [`stdlib/getsubopt`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/getsubopt.c) | 输出 | 待接入 |
| [`stdlib/mkostemps`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/mkostemps.c) | 输出 | 待接入 |
| [`stdlib/mktemp`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/mktemp.c) | 退出 | 待接入 |
| [`stdlib/qsort`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/qsort.c) | 输出 | 待接入 |
| [`stdlib/rand`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/rand.c) | 输出 | 部分证据 |
| [`stdlib/rand48`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/rand48.c) | 输出 | 待接入 |
| [`stdlib/random`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/random.c) | 输出 | 待接入 |
| [`stdlib/realpath`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/realpath.c) | 退出 | 待接入 |
| [`stdlib/strtod`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/strtod.c) | 输出 | 待接入 |
| [`stdlib/strtol`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/strtol.c) | 输出 | 待接入 |
| [`stdlib/strtoul`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/strtoul.c) | 输出 | 待接入 |
| [`stdlib/system`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/system.c) | 输出 | 待接入 |
| [`string/mem`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/mem.c) | 输出 | 待接入 |
| [`string/memcpy`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/memcpy.c) | 输出 | 待接入 |
| [`string/memmem`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/memmem.c) | 输出 | 待接入 |
| [`string/stpcpy`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/stpcpy.c) | 输出 | 待接入 |
| [`string/stpncpy`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/stpncpy.c) | 输出 | 待接入 |
| [`string/strcat`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/strcat.c) | 输出 | 待接入 |
| [`string/strchr`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/strchr.c) | 输出 | 待接入 |
| [`string/strchrnul`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/strchrnul.c) | 输出 | 待接入 |
| [`string/strcpy`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/strcpy.c) | 输出 | 待接入 |
| [`string/strcspn`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/strcspn.c) | 输出 | 待接入 |
| [`string/strlen`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/strlen.c) | 输出 | L1（c2rust） |
| [`string/strncmp`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/strncmp.c) | 输出 | 待接入 |
| [`string/strpbrk`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/strpbrk.c) | 输出 | 待接入 |
| [`string/strrchr`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/strrchr.c) | 输出 | 待接入 |
| [`string/strsep`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/strsep.c) | 输出 | 待接入 |
| [`string/strsignal`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/strsignal.c) | 输出 | 待接入 |
| [`string/strspn`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/strspn.c) | 输出 | 待接入 |
| [`string/strstr`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/strstr.c) | 输出 | 待接入 |
| [`string/strtok`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/strtok.c) | 输出 | 待接入 |
| [`string/strtok_r`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/string/strtok_r.c) | 输出 | 待接入 |
| [`strings`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/strings.c) | 输出 | 待接入 |

</details>

<details>
<summary>信号和非局部跳转（61 项）</summary>

| ID 与上游源码 | 判据 | 支持程度 |
| --- | --- | --- |
| [`psignal`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/psignal.c) | 退出 | 待接入 |
| [`sa_restart`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sa_restart.c) | 退出 | 待接入 |
| [`setjmp`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/setjmp.c) | 输出 | 待接入 |
| [`sigaction`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sigaction.c) | 输出 | 待接入 |
| [`sigaltstack`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sigaltstack.c) | 输出 | 待接入 |
| [`signal`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signal.c) | 输出 | 待接入 |
| [`signals/kill-child`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/kill-child.c) | 退出 | 待接入 |
| [`signals/kill-group`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/kill-group.c) | 退出 | 待接入 |
| [`signals/kill-invalid`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/kill-invalid.c) | 退出 | 待接入 |
| [`signals/kill-permission`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/kill-permission.c) | 退出 | 待接入 |
| [`signals/kill-self`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/kill-self.c) | 退出 | 待接入 |
| [`signals/kill0-self`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/kill0-self.c) | 退出 | 待接入 |
| [`signals/killpg-child`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/killpg-child.c) | 退出 | 待接入 |
| [`signals/killpg-esrch`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/killpg-esrch.c) | 退出 | 待接入 |
| [`signals/killpg-invalid`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/killpg-invalid.c) | 退出 | 待接入 |
| [`signals/killpg-self`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/killpg-self.c) | 退出 | 待接入 |
| [`signals/killpg0-self`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/killpg0-self.c) | 退出 | 待接入 |
| [`signals/pthread_kill-invalid`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/pthread_kill-invalid.c) | 退出 | 待接入 |
| [`signals/pthread_kill-self`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/pthread_kill-self.c) | 退出 | 待接入 |
| [`signals/pthread_kill0-self`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/pthread_kill0-self.c) | 退出 | 待接入 |
| [`signals/raise-compliance`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/raise-compliance.c) | 退出 | 待接入 |
| [`signals/sigaddset-add`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigaddset-add.c) | 退出 | 待接入 |
| [`signals/sigdelset-delete`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigdelset-delete.c) | 退出 | 待接入 |
| [`signals/sigismember-invalid`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigismember-invalid.c) | 退出 | 待接入 |
| [`signals/sigismember-valid`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigismember-valid.c) | 退出 | 待接入 |
| [`signals/signal-h`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/signal-h.c) | 退出 | 待接入 |
| [`signals/signal-h-2`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/signal-h-2.c) | 退出 | 待接入 |
| [`signals/signal-handle_return`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/signal-handle_return.c) | 退出 | 待接入 |
| [`signals/signal-handler`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/signal-handler.c) | 退出 | 待接入 |
| [`signals/signal-handler2`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/signal-handler2.c) | 退出 | 待接入 |
| [`signals/signal-ignore`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/signal-ignore.c) | 退出 | 待接入 |
| [`signals/signal-invalid`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/signal-invalid.c) | 退出 | 待接入 |
| [`signals/signal-uncatchable`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/signal-uncatchable.c) | 退出 | 待接入 |
| [`signals/sigpause-invalid`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigpause-invalid.c) | 退出 | 待接入 |
| [`signals/sigpause-revert`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigpause-revert.c) | 退出 | 待接入 |
| [`signals/sigpause-suspend`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigpause-suspend.c) | 退出 | 待接入 |
| [`signals/sigprocmask-10`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigprocmask-10.c) | 退出 | 待接入 |
| [`signals/sigprocmask-11`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigprocmask-11.c) | 退出 | 待接入 |
| [`signals/sigprocmask-3`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigprocmask-3.c) | 退出 | 待接入 |
| [`signals/sigprocmask-4`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigprocmask-4.c) | 退出 | 待接入 |
| [`signals/sigprocmask-5`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigprocmask-5.c) | 退出 | 待接入 |
| [`signals/sigprocmask-6`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigprocmask-6.c) | 退出 | 待接入 |
| [`signals/sigprocmask-7`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigprocmask-7.c) | 退出 | 待接入 |
| [`signals/sigprocmask-8`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigprocmask-8.c) | 退出 | 待接入 |
| [`signals/sigprocmask-9`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigprocmask-9.c) | 退出 | 待接入 |
| [`signals/sigprocmask-blocksingle`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigprocmask-blocksingle.c) | 退出 | 待接入 |
| [`signals/sigrelse-1`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigrelse-1.c) | 退出 | 待接入 |
| [`signals/sigrelse-2`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigrelse-2.c) | 退出 | 待接入 |
| [`signals/sigrelse-3`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigrelse-3.c) | 退出 | 待接入 |
| [`signals/sigsegv`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigsegv.c) | 退出 | 待接入 |
| [`signals/sigset-1`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigset-1.c) | 退出 | 待接入 |
| [`signals/sigset-10`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigset-10.c) | 退出 | 待接入 |
| [`signals/sigset-2`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigset-2.c) | 退出 | 待接入 |
| [`signals/sigset-3`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigset-3.c) | 退出 | 待接入 |
| [`signals/sigset-4`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigset-4.c) | 退出 | 待接入 |
| [`signals/sigset-5`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigset-5.c) | 退出 | 待接入 |
| [`signals/sigset-9`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigset-9.c) | 退出 | 待接入 |
| [`signals/stackoverflow`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/stackoverflow.c) | 退出 | 待接入 |
| [`sigsetjmp`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sigsetjmp.c) | 输出 | 待接入 |
| [`unistd/alarm`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/alarm.c) | 输出 | 待接入 |
| [`unistd/alarm_fn`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/alarm_fn.c) | 输出 | 待接入 |

</details>

<details>
<summary>网络、事件和终端（27 项）</summary>

| ID 与上游源码 | 判据 | 支持程度 |
| --- | --- | --- |
| [`arpa_inet/inet6`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/arpa_inet/inet6.c) | 输出 | 待接入 |
| [`arpa_inet/inet_addr`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/arpa_inet/inet_addr.c) | 输出 | 待接入 |
| [`arpa_inet/inet_pton`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/arpa_inet/inet_pton.c) | 输出 | 待接入 |
| [`arpainet`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/arpainet.c) | 输出 | 待接入 |
| [`net/if`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/net/if.c) | 退出 | 待接入 |
| [`netdb/getaddrinfo`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/netdb/getaddrinfo.c) | 退出 | 待接入 |
| [`netdb/getaddrinfo_null`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/netdb/getaddrinfo_null.c) | 退出 | 待接入 |
| [`netdb/netdb`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/netdb/netdb.c) | 退出 | 待接入 |
| [`poll/poll`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/poll/poll.c) | 退出 | 待接入 |
| [`poll/pollnval`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/poll/pollnval.c) | 输出 | 待接入 |
| [`pty/forkpty`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pty/forkpty.c) | 退出 | 待接入 |
| [`sys_epoll/epoll`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_epoll/epoll.c) | 退出 | 待接入 |
| [`sys_epoll/epoll_del`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_epoll/epoll_del.c) | 退出 | 待接入 |
| [`sys_epoll/epollet`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_epoll/epollet.c) | 退出 | 待接入 |
| [`sys_ioctl/tiocsctty`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_ioctl/tiocsctty.c) | 退出 | 待接入 |
| [`sys_select/pselect`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_select/pselect.c) | 输出 | 待接入 |
| [`sys_select/select`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_select/select.c) | 输出 | 待接入 |
| [`sys_select/select_timed`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_select/select_timed.c) | 输出 | 待接入 |
| [`sys_socket/getpeername`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_socket/getpeername.c) | 退出 | 待接入 |
| [`sys_socket/getsockopt`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_socket/getsockopt.c) | 输出 | 待接入 |
| [`sys_socket/msg_nosignal`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_socket/msg_nosignal.c) | 退出 | 待接入 |
| [`sys_socket/recv`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_socket/recv.c) | 输出 | 待接入 |
| [`sys_socket/recvfrom`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_socket/recvfrom.c) | 输出 | 待接入 |
| [`sys_socket/unixnonblock`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_socket/unixnonblock.c) | 输出 | 待接入 |
| [`sys_socket/unixrecv`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_socket/unixrecv.c) | 输出 | 待接入 |
| [`sys_socket/unixrecvfrom`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_socket/unixrecvfrom.c) | 输出 | 待接入 |
| [`sys_socket/unixsocketpair`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_socket/unixsocketpair.c) | 输出 | 待接入 |

</details>

<details>
<summary>启动、加载和其他系统接口（35 项）</summary>

| ID 与上游源码 | 判据 | 支持程度 |
| --- | --- | --- |
| [`args`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/args.c) | 输出 | 待接入 |
| [`assert`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/assert.c) | 输出 | 待接入 |
| [`constructor`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/constructor.c) | 输出 | 待接入 |
| [`destructor`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/destructor.c) | 输出 | 待接入 |
| [`dlfcn`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/dlfcn.c) | 输出 | not-applicable |
| [`dlopen_scopes`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/dlopen_scopes.c) | 输出 | not-applicable |
| [`err`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/err.c) | 输出 | 待接入 |
| [`errno`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/errno.c) | 输出 | 待接入 |
| [`error`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/error.c) | 输出 | 待接入 |
| [`features`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/features.c) | 输出 | 待接入 |
| [`fmtmsg`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/fmtmsg.c) | 输出 | 待接入 |
| [`grp/getgrgid_r`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/grp/getgrgid_r.c) | 退出 | 待接入 |
| [`grp/getgrnam_r`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/grp/getgrnam_r.c) | 退出 | 待接入 |
| [`grp/getgrouplist`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/grp/getgrouplist.c) | 退出 | 待接入 |
| [`grp/getgroups`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/grp/getgroups.c) | 退出 | 待接入 |
| [`grp/gr_iter`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/grp/gr_iter.c) | 退出 | 待接入 |
| [`includes`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/includes.c) | 退出 | not-applicable |
| [`iso646`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/iso646.c) | 输出 | 待接入 |
| [`limits`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/limits.c) | 退出 | 待接入 |
| [`limits_cpp`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/limits.cpp) | 退出 | not-applicable |
| [`link/dl-iterate-phdr`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/link/dl-iterate-phdr.c) | 退出 | not-applicable |
| [`pwd`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pwd.c) | 退出 | 待接入 |
| [`sys_syslog/syslog`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_syslog/syslog.c) | 输出 | 待接入 |
| [`sys_utsname/uname`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_utsname/uname.c) | 退出 | 待接入 |
| [`unistd/confstr`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/confstr.c) | 输出 | 待接入 |
| [`unistd/constants`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/constants.c) | 输出 | 待接入 |
| [`unistd/exec`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/exec.c) | 输出 | 待接入 |
| [`unistd/gethostname`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/gethostname.c) | 退出 | 待接入 |
| [`unistd/getid`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/getid.c) | 退出 | 待接入 |
| [`unistd/getopt`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/getopt.c) | 输出 | 待接入 |
| [`unistd/getopt_long`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/getopt_long.c) | 输出 | 待接入 |
| [`unistd/nice`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/nice.c) | 输出 | 待接入 |
| [`unistd/setid`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/setid.c) | 退出 | 待接入 |
| [`unistd/swab`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/swab.c) | 输出 | 待接入 |
| [`unistd/sysconf`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/sysconf.c) | 退出 | 待接入 |

</details>

### 清单之外的源码与库内单元测试
r[kernel-userspace.relibc.other]

以下两组独立于 316 项系统测试。清单外的源文件需要先核对目标条件和上游启动方式。库内 Rust 单元测试需要单独的测试入口，调用过同名库函数不会自动执行这些断言。

<details>
<summary>默认配置未选中的 C 源文件（29 份，按文件追踪）</summary>

下表按源码路径清点，排除用于动态链接的 libfoo、libfoobar 和两个 sharedlib 文件。未选中不代表应当在 Redox 上启用。

| 源文件 | 支持程度 |
| --- | --- |
| [`futex.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/futex.c) | 未单独接入 |
| [`futimens.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/futimens.c) | 未单独接入 |
| [`mkfifo.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/mkfifo.c) | 未单独接入 |
| [`pthread/customstack.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pthread/customstack.c) | 未单独接入 |
| [`pthread/thread_fork.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/pthread/thread_fork.c) | 两轮通过，pending |
| [`ptrace.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/ptrace.c) | 未单独接入 |
| [`redox_ring.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/redox_ring.c) | 未单独接入 |
| [`redox_ring_dyn.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/redox_ring_dyn.c) | 未单独接入 |
| [`redox_syscall.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/redox_syscall.c) | 未单独接入 |
| [`sigchld.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sigchld.c) | 未单独接入 |
| [`signals/ppoll-block.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/ppoll-block.c) | 未单独接入 |
| [`signals/pthread_kill-child.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/pthread_kill-child.c) | 未单独接入 |
| [`signals/sigpause-error.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigpause-error.c) | 未单独接入 |
| [`signals/sigpause-pause.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/signals/sigpause-pause.c) | 未单独接入 |
| [`sigqueue.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sigqueue.c) | 未单独接入 |
| [`spawn.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/spawn.c) | 未单独接入 |
| [`stdlib/ptsname.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/stdlib/ptsname.c) | 未单独接入 |
| [`sys_mman/fmap.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_mman/fmap.c) | 未单独接入 |
| [`sys_resource/getrusage.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_resource/getrusage.c) | 未单独接入 |
| [`sys_socket/shutdown.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_socket/shutdown.c) | 未单独接入 |
| [`sys_socket/unixpeername.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_socket/unixpeername.c) | 未单独接入 |
| [`sys_socket/unixrecvearly.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_socket/unixrecvearly.c) | 未单独接入 |
| [`sys_socket/unixscmrights.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_socket/unixscmrights.c) | 未单独接入 |
| [`sys_socket/unixwrite.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/sys_socket/unixwrite.c) | 未单独接入 |
| [`termios.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/termios.c) | 未单独接入 |
| [`time/times.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/time/times.c) | 未单独接入 |
| [`unistd/getpass.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/getpass.c) | 未单独接入 |
| [`unistd/isatty.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/isatty.c) | 未单独接入 |
| [`unistd/link.c`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/link.c) | 未单独接入 |

</details>

<details>
<summary>库内 Rust 单元测试（64 项，均未单独接入）</summary>

按源码中的独立 `#[test]` 声明计数，包含受目标条件约束的函数。每个函数名链接到其声明。

| 文件 | 未接入的测试函数 |
| --- | --- |
| `src/c_vec.rs` | [`push_pop`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/c_vec.rs#L246)、[`extend_from_slice`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/c_vec.rs#L256)、[`dropped`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/c_vec.rs#L267) |
| `src/header/netdb/lookup.rs` | [`dns_response_dns_google`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/header/netdb/lookup.rs#L379)、[`dns_response_fake_with_nums`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/header/netdb/lookup.rs#L400)、[`dns_response_empty`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/header/netdb/lookup.rs#L421) |
| `src/header/time/strptime.rs` | [`am_pm_parser_works`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/header/time/strptime.rs#L554) |
| `src/io/buffered.rs` | [`test_buffered_reader`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/buffered.rs#L803)、[`test_buffered_reader_seek`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/buffered.rs#L840)、[`test_buffered_reader_seek_relative`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/buffered.rs#L855)、[`test_buffered_reader_seek_underflow`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/buffered.rs#L872) |
| `src/io/buffered.rs` | [`test_buffered_writer`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/buffered.rs#L921)、[`test_buffered_writer_inner_flushes`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/buffered.rs#L955)、[`test_buffered_writer_seek`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/buffered.rs#L964)、[`test_read_until`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/buffered.rs#L979) |
| `src/io/buffered.rs` | [`test_line_buffer_fail_flush`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/buffered.rs#L1000)、[`test_line_buffer`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/buffered.rs#L1028)、[`test_read_line`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/buffered.rs#L1045)、[`test_short_reads`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/buffered.rs#L1074) |
| `src/io/buffered.rs` | [`dont_panic_in_drop_on_panicked_flush`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/buffered.rs#L1091)、[`erroneous_flush_retried`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/buffered.rs#L1174) |
| `src/io/cursor.rs` | [`test_vec_writer`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L362)、[`test_mem_writer`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L372)、[`test_mem_mut_writer`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L382)、[`test_box_slice_writer`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L393) |
| `src/io/cursor.rs` | [`test_buf_writer`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L411)、[`test_buf_writer_seek`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L432)、[`test_buf_writer_error`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L460)、[`test_mem_reader`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L469) |
| `src/io/cursor.rs` | [`test_boxed_slice_reader`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L491)、[`read_to_end`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L513)、[`test_slice_reader`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L521)、[`test_read_exact`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L543) |
| `src/io/cursor.rs` | [`test_buf_reader`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L561)、[`seek_past_end`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L584)、[`seek_past_i64`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L605)、[`seek_before_0`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L654) |
| `src/io/cursor.rs` | [`test_seekable_mem_writer`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L671)、[`vec_seek_past_end`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L705)、[`vec_seek_before_0`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L712)、[`vec_seek_and_write_past_usize_max`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/cursor.rs#L719) |
| `src/io/mod.rs` | [`read_until`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/mod.rs#L2034)、[`split`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/mod.rs#L2053)、[`read_line`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/mod.rs#L2067)、[`read_to_end`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/mod.rs#L2100) |
| `src/io/mod.rs` | [`read_to_string`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/mod.rs#L2121)、[`read_exact`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/mod.rs#L2138)、[`read_exact_slice`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/mod.rs#L2159)、[`take_eof`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/mod.rs#L2187) |
| `src/io/mod.rs` | [`chain_bufread`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/mod.rs#L2234)、[`chain_zero_length_read_is_not_eof`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/io/mod.rs#L2247) |
| `src/platform/redox/exec.rs` | [`parse_interpreter_without_space`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/platform/redox/exec.rs#L546)、[`parse_interpreter_with_space`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/platform/redox/exec.rs#L551)、[`parse_interpreter_with_arg`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/platform/redox/exec.rs#L556)、[`parse_interpreter_with_arg_and_space`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/platform/redox/exec.rs#L565) |
| `src/platform/redox/exec.rs` | [`parse_interpreter_with_multiple_spaces`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/platform/redox/exec.rs#L574)、[`parse_interpreter_with_script`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/platform/redox/exec.rs#L583)、[`parse_interpreter_with_script_and_space`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/platform/redox/exec.rs#L588)、[`parse_interpreter_with_script_args_space`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/platform/redox/exec.rs#L597) |
| `src/platform/redox/exec.rs` | [`parse_interpreter_no_shebang`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/platform/redox/exec.rs#L606)、[`parse_interpreter_empty`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/platform/redox/exec.rs#L622)、[`parse_interpreter_no_interpreter_fail`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/platform/redox/exec.rs#L635)、[`parse_interpreter_no_interpreter_space_fail`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/platform/redox/exec.rs#L642) |
| `src/platform/redox/exec.rs` | [`parse_interpreter_no_interpreter_script_fail`](https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/src/platform/redox/exec.rs#L649) |

</details>

**更新方法。** 在 `Redox/relibc/tests` 运行 `make -f Makefile.kmiri.mk` 导出默认清单，按 source 去重并保留 run 判据。选择单项时加 `CASE=unistd/write` 等过滤条件。再用[单项运行器](#r-kernel-userspace.replay)检查对应的 `relibc/…` ID，核实原始库路径、上游断言和两轮日志。只有审查完成后才改等级，同时更新[覆盖表](../appendix/redox-userspace-support.md#r-redox.user.library.coverage)和[默认清单统计](../appendix/redox.md#r-redox.coverage.system)。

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

[lib-manifest]: https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/Makefile.kmiri.mk
[lib-runner]: https://github.com/KMiri-rs/redox-os/blob/c531f3fbc948224e780003f8ece2e2ac15589a83/scripts/kmiri-case.py#L15-L50
[lib-hooks]: https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/unistd/fork.c
[lib-time]: https://github.com/TongmingLAIC/KMiri-rs/blob/d3e34d579c70a1a21b3f963bde7a1f06cc1d4d38/user-programs/redox/original.rs#L19-L36
[lib-map]: https://github.com/TongmingLAIC/KMiri-rs/blob/d3e34d579c70a1a21b3f963bde7a1f06cc1d4d38/user-programs/redox/original.rs#L58-L119
[lib-file]: https://github.com/TongmingLAIC/KMiri-rs/blob/d3e34d579c70a1a21b3f963bde7a1f06cc1d4d38/user-programs/redox/original.rs#L171-L277
[lib-pipe]: https://github.com/TongmingLAIC/KMiri-rs/blob/d3e34d579c70a1a21b3f963bde7a1f06cc1d4d38/user-programs/redox/original.rs#L310-L388
[lib-clock]: https://github.com/TongmingLAIC/KMiri-rs/blob/d3e34d579c70a1a21b3f963bde7a1f06cc1d4d38/user-programs/redox/original.rs#L47-L56
[lib-raw]: https://github.com/TongmingLAIC/KMiri-rs/blob/d3e34d579c70a1a21b3f963bde7a1f06cc1d4d38/user-programs/redox/original.rs#L38-L45
[lib-nested]: https://github.com/TongmingLAIC/KMiri-rs/blob/d3e34d579c70a1a21b3f963bde7a1f06cc1d4d38/user-programs/redox/original.rs#L279-L308
[lib-main]: https://github.com/TongmingLAIC/KMiri-rs/blob/d3e34d579c70a1a21b3f963bde7a1f06cc1d4d38/user-programs/redox/original.rs#L440-L474
