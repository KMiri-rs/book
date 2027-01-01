# 现状评估：Redox 内核、relibc 与用户态测例的进度与瓶颈
r[kernel-userspace-review.overview]

本文对照[解释执行内核的原生用户态测试](kernel-userspace.md#r-kernel-userspace.overview)、[Redox 的 KMiri 适配](../appendix/redox.md#r-redox.overview)、[Redox 适配路线图](../appendix/redox-roadmap.md#r-redox.roadmap.overview)、[Redox 用户态测试与内核切换](../appendix/redox-userspace-support.md#r-redox.user.overview)、[fork 设计与管道测试](../appendix/redox-userspace-support/fork.md#r-redox.user.fork.design)、[ACID 用户态测试](../appendix/redox-userspace-support/acid.md#r-redox.user.acid)与[Redox 测试的 Rust 重写规则](../appendix/redox-tests.md#r-redox.tests.overview)，结合当前工作区代码（`user-programs/redox/`、`Redox/src/startup/memory/kmiri/user.rs`、`Redox/relibc/kmiri/`、`Redox/redox-os/scripts/kmiri-case.py`）评估剩余工作的规模、结构性瓶颈与推进策略。

若不迁就现有临时接法，基于本次评估得出的第一性原理重构方案见[解释执行内核系统库与用户态测试的重新设计](../kernel-userspace-redesign.md#r-userspace-redesign.overview)，Phase 0 测例清单治理与 5 项 `c2rust` 试点的落地记录见 [Phase 0 适配记录](../kernel-userspace-redesign/phase0.md#r-userspace-redesign.phase0.overview)。

## 基线盘点：五阶段位置与各套件逐例账本
r[kernel-userspace-review.baseline]

对照[用户态路线图](kernel-userspace.md#r-kernel-userspace.roadmap)的五个阶段：

- **阶段 1（脚本重放）与阶段 2（解释直接发 syscall 的 Rust 程序）**：已建立稳定对照路径。
- **阶段 3（解释目标系统库 `relibc` 的原始 Rust MIR）**：已验证文件、管道、页映射、时钟与部分进程/线程路径，但仍处于早期覆盖阶段。
- **阶段 4（接入目标平台的 Rust 标准库 `std`）与阶段 5（直接选择上游 Rust 测试源码零修改运行）**：尚未起步。

按 `redox-os/config/auto-test.toml` 与各子模块的去重口径，当前逐例进度汇总如下：

| 测试范围 / 套件 | 总数或候选基数 | 已通过 / 覆盖状态 | 剩余待接入 / 未独立验收 | 备注与统计口径 |
| --- | ---: | --- | --- | --- |
| `relibc` 默认清单（`Makefile.kmiri.mk`） | 316（324 个二进制按 `source` 去重：200 项比对输出，116 项仅查退出码） | **13 项 L1**（8 项手写 + 5 项 `c2rust`）、14 项部分证据、**6 项 `not-applicable`**、0 项原件 C | **待接入 283 项；未独立验收（扣除不适用）297 项（316 − 13 − 6）** | L1 含既有 8 项手写及 Phase 0 新增 5 项 `c2rust`（`string/strlen`、`stdio/sprintf`、`sys_mman/posix_madvise`、`fcntl/fcntl`、`sys_uio/basic`）；`posix_madvise` 已由部分证据升级为 L1 |
| `relibc` 默认清单外 C 源文件 | 29 份（排除动态库辅助文件） | `pthread/thread_fork` 两轮通过，等级 `pending` | 待接入 28 份（`thread_fork` 等级待审） | 清单外单列：两轮共回收 24 个子进程、完成 24 次休眠与 8 次 join；另含补充回归 `pthread/main_fork` 与嵌套 `unistd/fork` 继续单列，不计入 316 项分母 |
| `relibc` 库内 Rust 单元测试 | 64 项 `#[test]` | 0 项 | 64 项 | I/O 44、Redox `exec` 解析 13、`c_vec` 3、`netdb` 3、`strptime` 1 |
| `ACID`（`7bac8bcf` 注册表） | 49 项测试 + 10 项基准 | **1 项 `raw-abi`**（`acid/efault`）、**3 项 `not-applicable`**，原件 0 项 | 45 项可运行测试（+ 10 项基准） | `efault` 保留裸 `syscall3` 边界，单列统计，不计入 `relibc` L1；3 项内联汇编专项保留分母并标 `not-applicable` |
| `Sortix os-test`（`a9a7b87c`） | 6,088 项（扣除 3,917 项编译与命名空间检查，剩 **2,171 项运行时候选**） | **1 项 L1**（`basic/time/clock_gettime`） | 2,170 项（含配方挂起跳过 5 项） | 与 `relibc` 13 项合计跨套件 14 项 L1；`auto-test` 2,536 项运行时候选中等价/转译跑通 15 项（0.591%） |
| `RedoxFS` 与在线文件服务 | 上游 48 项 + 新增 5 项 = 53 项 | 独立跑通 8 项 + 录制重放 1 项；另含 3 项内核在线联调 | 上游 44 项（含 7 项依赖挂载） | 在线联调为 `scheme/live`、`scheme/live-offsets`、`scheme/live-disconnect`，单列统计 |
| 已暴露并修复的独立根因 UB | — | **8 处** | — | 运行时 7 处（含 Phase 0 `fcntl` 可变参数 UB #08）、编译期常量求值 1 处；详见[适配期间的未定义行为](../appendix/redox.md#r-redox.ub) |

单看阶段 3 的进程创建子项，`pthread_atfork` 尚未开始实现；完成 Phase 0 后，[部分证据清单](kernel-userspace.md#r-kernel-userspace.relibc.gaps)剩余 14 个上游 ID（`sys_mman/posix_madvise` 已升级为 L1），连同 283 项待接入用例合计 **297 项**可运行目标仍待独立验收（另有 6 项 `not-applicable` 保留在 316 分母中）；清单外的 `pthread/thread_fork` 以及补充回归 `pthread/main_fork`、嵌套 `unistd/fork` 继续单列统计。

## 为什么沿当前接法逐例推进走不完剩余测例
r[kernel-userspace-review.bottlenecks]

现有实现证明了“在 KMiri 中同时解释 Redox 内核与 `relibc` 原始 MIR 并捕获真实 UB”的可行性，但代码结构上存在六个硬瓶颈。如果不先解决结构问题，仅靠沿着当前顺序逐例平移，无法消化 `relibc` 尚未独立验收的 308 项（含 15 项部分证据与 293 项待接入）以及 `ACID`、`Sortix` 的数千项测例。

### 单测例横跨五处手工登记且锁死编译期构建
r[kernel-userspace-review.bottlenecks.coupling]

每接入一个新用例，当前必须手工同步改动五处位置：

1. `Redox/kmiri.sh` 中的用例名白名单与模式校验；
2. `user-programs/redox/console.rs` 中的 `main()` 分派、`client_count()`、`threaded()` 与 `library_fork()`；
3. `user-programs/redox/original.rs` 中的 Rust 翻译入口；
4. `Redox/redox-os/scripts/kmiri-case.py` 中的 `cases`、`paths`、`operations` 三张表；
5. 涉及并发或 `fork` 时，还需在运行器中手写专用日志正则审计函数（如 `fork_transfer`、`worker_forks`）。

更严重的是，`console.rs` 通过编译期宏 `option_env!("REDOX_KMIRI_CASE")` 选择用例，并通过临时 Cargo 清单将用户程序作为 `#![no_std]` 库静态编入内核自身二进制。由此带来三个直接后果：

- **每次切换用例都要重新编译内核与 `relibc`**，运行器默认超时高达 900 秒，`pthread/thread_fork` 高达 3600 秒；
- **并行执行不同用例会踩踏共享构建目录**（`fsync` 与 `ftruncate` 并行运行时已实际发生产物覆盖）；
- **单二进制静态拼装无法容纳多个独立用户程序**（例如 `execve` 切换可执行文件或同时装载多个独立守护进程），也无法在不污染内核 `#![no_std]` 图的前提下接入用户态 Rust `std`。

### 手工重写 C 用例与人工逐条等价审计的吞吐上限
r[kernel-userspace-review.bottlenecks.translation]

按[重写规则](../appendix/redox-tests.md#r-redox.tests.checklist)，当前每条 C 测试都需要人工阅读上游源码、手工翻译为 Rust 入口，再逐项审计是否保留了所有 `ERROR_IF` 宏、错误路径、边界参数与期望输出。该流程在前 10 个原型用例上有效，但面对 `relibc` 尚未独立验收的 308 项（15 项部分证据与 293 项待接入）以及 `Sortix` 2,170 项 C 测试，人工翻译和逐条审查的吞吐远远不够，且容易产生同名回归混淆（如嵌套 `relibc/unistd/fork` 回归与上游测试 `unistd/fork.c` 重名）或漏掉隐含断言。

### 私有堆与用户页表双内存割裂，传输槽与 futex 代理触顶
r[kernel-userspace-review.bottlenecks.memory]

当前用户态执行流的栈、Rust 堆分配、全局静态对象与 `Tcb` 都驻留在解释器私有内存中，**并未映射到内核页表可见的用户虚拟地址**。因此每次跨用户/内核边界都必须经过手工适配：

- **固定单页传输缓冲**：`Redox/relibc/kmiri/transport.rs` 仅在引导页中划出 `DATA = 0x1700` 到 `0x2000` 的固定槽位（容量 `CAP = 2304` 字节），系统调用前逐字节 `UPtr::store` 拷入，返回后逐字节 `UPtr::load` 拷回。读、写超限时的行为不同：超长写入或经 `input` 传递的路径在超过 2304 字节时会直接收到 `E2BIG`，而 `read` 则以 `bytes.len().min(CAP)` 发起较短请求，单次读取最多请求 2304 字节并在成功后只拷回实际读到的字节（不自行循环补读的调用方会观察到截断短读）。迁移到统一用户内存时，应分别用 2305 字节的读和写作为边界回归。
- **64 槽 futex 代理无释放逻辑**：`Redox/relibc/kmiri/thread_transport.rs` 的 `lock_address` 在 `0x1300` 起的 64 项地址表中保存解释器私有 `AtomicU32` 的锁地址，在 `0x1600` 起另放 64 个 32 位代数字，且**没有任何释放槽位的逻辑**。因此限制并非仅与并发度有关：即使锁是顺序创建和销毁、毫无并发的，同一张表累计遇到第 65 个不同锁地址就会耗尽并触发 panic；而且内核 `SYS_FUTEX` 实际操作的是代理页而非同步变量本身所在的真实用户内存页。
- **无法自然支持指针嵌套与长生命周期用户缓冲**：遇到 `readv`/`writev`（`iovec` 数组内含二级用户指针）、`redox-scheme` 共享队列（`Sqe` 结构携带缓冲区地址）、跨进程 `MAP_SHARED` 上的 pthread 互斥锁/条件变量/信号量、信号栈 `ucontext_t`/`sigaltstack`，以及 `brk`/`dlmalloc` 直接切分 `mmap` 页时，临时拷贝模型会迅速触顶。

### 构建期源码字符串替换带来语义偏移与维护脆弱性
r[kernel-userspace-review.bottlenecks.patching]

由于用户库未按原生 Redox 目标独立编译，`Redox/relibc/kmiri/prepare.py` 与 `threads.py` 在临时构建副本上执行大量字符串替换来让 `relibc` 编进宿主目标内核：

- 文本替换 `target_os = "linux"` / `"redox"`，删除 `#[unsafe(no_mangle)]`（导致外部 `libc` crate 或转译后的 C 代码无法按 C 符号链接到 `relibc`）、移除 `#![feature(c_variadic)]` 相关限制与 `.init_array` 构造段、将 `intrinsics::abort()` 替换为 `panic!`；
- 把 `stdlib` 中的 `RNG` 与 `RNG_SAMPLER` 改为 `#[thread_local]`，违背 POSIX 中 `rand()`/`srand()` 为进程级共享状态的语义；
- 曾把 `PROC_CONTROL_STRUCT`、`CLONE_LOCK` 等静态变量改为 `#[thread_local]`，多线程下不得不额外引入 `.kmiri_process` 链接段特判来补救；
- 把 `Tcb::new` 的真实页映射替换为 `Box::new_uninit`（`tls_len = 0`），脱离了真实的 TLS 页布局与对齐校验。

这种补丁层每多覆盖一个子系统就膨胀一截，不仅对上游小改动极度脆弱，而且会在不知不觉中扭曲被测库代码的真实语义。

### 内核内置私有引导进程服务绕过微内核真实协议
r[kernel-userspace-review.bottlenecks.procmgr]

Redox 是微内核架构，进程关系、PID/PGID/会话、`waitpid`、`kill`、`exec` 与孤儿进程收养本应由用户态 `procmgr`（`redox-os/base`）和 `redox-rt` 协同完成。但当前 `Redox/src/startup/memory/kmiri/user.rs` 在内核侧内置了一套私有调用号（`0xfffa..0xffff`）和静态自旋锁表 `CHILDREN`：

- 仅当 `redox_console::threaded()` 为真时才向 `CHILDREN` 登记子进程；
- 对 `waitpid` 选项的裁剪发生在两层：构建副本中的 `redox-rt`（见 `Redox/relibc/kmiri/threads.py`）先拒绝 `pid == 0`（返回 `ENOSYS`）并将 `flags` 提取为布尔值 `flags.contains(WaitFlags::WNOHANG)`（`0` 或 `1`），其余选项的信息在进入内核前就已丢失；内核 `wait_child` 收到该位后只按指定正 PID 精确匹配。总体上，引导协议只传递是否非阻塞，并且只支持指定正 PID 的等待；
- 不支持等待任意子进程（`-1`）、按进程组等待（`0` 或 `<-1`）、信号终止状态（`WIFSIGNALED`/`WTERMSIG`）、`exec` 映像切换与 `O_CLOEXEC`。

如果继续沿着这条路补 `waitpid_multiple`、`kill-waitpid`、`fcntl/open`、`unistd/exec` 以及 `ACID` 的 18 个进程组/信号测例，本质上是在内核测试桩里重写一个残缺版 `procmgr`，既维护成本高，又让真正的 Rust `procmgr` 及其与 `redox-rt` 的 IPC 协议完全逃离了 KMiri 检查。

### 进程运行环境与标准退出收尾链条残缺
r[kernel-userspace-review.bottlenecks.env]

当前入口缺少统一的 `argc`/`argv`/`envp`/`auxv` 注入、标准输入通道、预置目录树与权限夹具，也未贯通 C 程序从 `main` 返回值经 `exit()`、`atexit` 回调、`stdio` 全流刷新到 `_exit(status)` 交付内核的完整退出链。这直接影响 116 项仅查退出状态的测试，以及 200 项依赖缓冲刷新后逐字节比对标准输出的测试。

## 不推翻现有架构时的渐进推进方案（M0–M8）与局限
r[kernel-userspace-review.incremental]

如果短期内维持现有单仓库嵌入架构，仍可通过“吞吐线（M1→M2→M3）”与“能力线（M0→M4→M5→M6→M7→M8）”并行推进来快速抬升覆盖数：

| 里程碑 | 核心工作 | 预期交付与验收标准 |
| --- | --- | --- |
| **M0 收尾待审项** | 审查清单外 `pthread/thread_fork` 并定级；按[回调设计](../appendix/redox-userspace-support/fork.md#r-redox.user.fork.hooks)实现进程级 `pthread_atfork`（`prepare` 逆序、`parent`/`child` 正序、跨线程注册、失败回滚补调 `parent`）；将 `unistd/fork` 升至 L1 | `fork.md` 的 A/B 顺序表逐项两轮通过 |
| **M1 用例基础设施** | 建立声明式测例注册表并生成 `kmiri.sh`、`console.rs` 与运行器配置；调研并切换为运行时选例（通过引导元数据传递用例名）；补齐通用输出/退出码/库入口审计、`exit()` 与 `stdio` 刷新链、串行批量运行器与文档表自动更新 | 现有 11 个 ID 全量迁入注册表，结果与迁移前一致 |
| **M2 翻译流水线试点** | 利用本机 `clang` 与 `c2rust`，以 `relibc/include` 预处理展开 `test_helpers.h` 的 `ERROR_IF` 宏并转译为 Rust，后处理扫描 `pub unsafe extern "C" fn` 将外部声明改写为 `relibc` 模块路径 | 5 个纯库用例试点通过，与手写翻译比对并敲定定级口径 |
| **M3 纯库用例批量** | 批量接入 `string`、`wchar`、`ctype`、`stdlib` 解析、`getopt`、`libgen`、`fnmatch`、`regex`、`endian`、`arpa_inet` 及不投递信号的 `sigset` 操作（约 100 项）；另用普通 Miri 跑 `relibc` 库内 61+ 项 Rust 单测并单列统计 | L1 覆盖数大幅抬升，新暴露 UB 独立归档 |
| **M4 文件与目录** | 为注册表增加预置目录树、`cwd`、`umask` 与权限夹具，推进剩余约 28 项文件/目录测试及基于文件的 `stdio` 测试（`fopen`、`fseek`、`rename`、`tempnam` 等） | 逐项记录暴露出的 RedoxFS 或内核接口缺口 |
| **M5 进程与线程** | 扩充引导进程服务的等待选项与退出状态编码，覆盖 `waitpid` 三例与 17 项 `pthread`/信号量测试；修正 `RNG` 进程级语义 | [部分证据表](kernel-userspace.md#r-kernel-userspace.relibc.gaps)的 15 项逐项完成定级 |
| **M6 信号与非局部跳转** | 新增用户流信号处理帧压栈与 `sigreturn` 原语；复用帧快照思路支持 `setjmp`/`longjmp`；恢复 `PROC_CONTROL_STRUCT` 进程级语义 | 先打通 `kill-self`、`raise` 等单进程信号测试，再推进约 50 项信号组 |
| **M7 事件、终端与网络** | `poll`/`select`/`epoll` 接入内核 event 机制；像 RedoxFS 一样在线运行上游 `ipcd` 与 `ptyd` 覆盖 Unix 域套接字与伪终端 | `poll`/`epoll`/`unixsocketpair`/`forkpty` 两轮回收通过 |
| **M8 标准库与上游套件** | 预研将用户态 Rust `std` 与内核 `#![no_std]` crate 图解耦的方案；接入 `ACID`（49 项）并将 `Sortix`（2,171 项）接入 M2 流水线 | 输出阶段 4/5 架构方案后再排期 |

**渐进方案的天花板**：M0–M3 可以快速验证机械翻译与纯库函数，但一旦进入 M4–M8，上述六个瓶颈会集中爆发——固定单页传输缓冲与 64 槽 futex 代理挡住复杂 I/O 与同步、`prepare.py` 文本补丁越积越脆弱、内核 `user.rs` 膨胀成假 `procmgr`，而阶段 4/5 所需的用户态 `std` 与多可执行文件 `exec` 在静态拼入内核的编译模型下根本无法自然落位。这也是[重新设计方案](../kernel-userspace-redesign.md#r-userspace-redesign.overview)主张从根部重构的原因。

## 测例适用性边界与统计口径校准
r[kernel-userspace-review.boundaries]

无论采用渐进方案还是重新设计，都需要对 `relibc` 316 项及跨套件分母做透明分类，避免把架构上不属于 MIR 解释范围的用例长期挂作“待接入”或用失真的替身凑数：

| 类别 | 涉及代表用例 | 限制根因 | 建议口径 |
| --- | --- | --- | --- |
| 原生 ELF 动态链接装载 | `dlfcn`、`dlopen_scopes`、`link/dl-iterate-phdr` | 依赖原生机器码 `.so` 动态重定位与 `ld_so` 执行 | 单列为 `not-applicable`（机器码动态链接） |
| C++ 运行时与纯头文件编译检查 | `pthread/init_cpp`、`limits_cpp`、`includes` | C++ ABI/异常机制与纯编译期检查不属于 Rust MIR 运行时目标 | 单列为 `not-applicable`（非 C/Rust 运行时） |
| 链接器段构造/析构 | `constructor`、`destructor` | 依赖 ELF `.init_array`/`.fini_array` 启动遍历（当前 `prepare.py` 直接移除了该段） | 仅在支持真实 `_start` 段表驱动后接入，之前标明阻塞 |
| 外部 C 数学库实现 | `math` | `relibc` 默认通过 `openlibm`（C 代码）提供数学函数，KMiri 无法解释外部 C 目标码 | 在 `kmiri` 配置下改接纯 Rust `libm` 后纳入覆盖，并单注数学后端 |
| 高迭代密码学算力用例 | `crypt/scrypt`、`crypt/pbkdf2`、`crypt/blowfish` | 解释器逐语句执行高轮次哈希极易超时 | 缩减轮次仅作调试；未按上游原参数跑完不得计为 L1 |
| 外部系统数据依赖 | `time/tzset`、`time/localtime`、`netdb/*` | 需要确定性的 `zoneinfo` 文件与 `/etc/hosts` 数据 | 纳入测试夹具预置后验收，不依赖宿主网络或宿主 `/etc` |

综合本次评估，推进后续工作的四项关键架构抉择归结为：

1. **C 测试翻译方式与等价等级正交记录**：手写 Rust 与 `c2rust` 属于不同的 `translation`（翻译方式），与 `source_language`、`actual_path` 分开记录；`L0`–`L3` 的 `audit_level` 继续按实际执行路径与上游判据评定，审计焦点放在预处理/转译工具链、构建期静态符号绑定检查以及运行期按输入的动态路径核验，而非完全依赖人工逐行改写；
2. **进程管理归属**：停止在内核 `user.rs` 里继续扩写 `0xfffa..0xffff` 引导桩，转为直接解释运行 Redox 上游用 Rust 编写的真实 `procmgr` 与核心守护进程；
3. **分母透明治理**：正式引入 `not-applicable` 分类，将机器码动态链接、C++、内联汇编专项与可解释的运行时候选清晰分离；
4. **解除内存与编译耦合**：放弃“内核静态链接用户代码 + `0x1700` 传输槽 + Python 源码补丁”的权宜方案，将 KMiri 的 **Mirch 伪架构** 完整延伸到用户态。具体设计见[解释执行内核系统库与用户态测试的重新设计](../kernel-userspace-redesign.md#r-userspace-redesign.overview)。
