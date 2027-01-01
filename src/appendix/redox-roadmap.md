# Redox 的 KMiri 适配路线图
r[redox.roadmap.overview]

**在线 RedoxFS、双核和 AArch64 单核引导均已通过。** 文件服务和客户端运行在不同的 Redox 地址空间。也可[分步重放](redox-userspace-support.md#r-redox.user.service.replay)定位协议差异。用户程序使用 Rust MIR，原始 C 可执行文件和完整 relibc 运行时另计。

## 阶段验收范围
r[redox.roadmap.scope]

| 阶段 | 已有的定向证据 | 范围限制 | UB 数量 |
| --- | --- | --- | ---: |
| 前期单元测试 | 工作窃取夹具 | 模拟 CPU 队列 | [1](redox.md#r-redox.ub.work-stealing) |
| 前期单核启动 | SRAT 初始化、首次内核任务切换 | x86-64 BSP 启动路径 | [2](redox.md#r-redox.ub.srat) |
| 0 来源和 ABI | 六份源码按提交导出，三个配方引用本地源码，62 项 ABI 对照一致 | 未构建全发行版镜像 | 0 |
| 1 用户任务 | 引导能力、跨页部分复制、只读保护、未映射页、两轮退出和回收 | 仅运行脚本和注册的 Rust 程序 | 0 |
| 2A relibc | write、gettimeofday、mmap、pipe、fsync、ftruncate、create、dup 八个 Rust 等价场景，文件服务也复用 read 和 write 转换 | 原始 C 程序执行数为 0，库路径已覆盖管道测试所需的单线程 fork | 0 |
| 2A 扩展：编译原始 relibc | pthread 布局检查修复后，write 和 create 各通过两轮 | 编译期常量求值，六条诊断来自同一宏 | [1](redox.md#r-redox.ub.pthread) |
| 2A 扩展：运行原始 relibc | gettimeofday、ftruncate 和 fsync 各通过两轮 L1 检查 | ftruncate 暴露共享 syscall 元数据对齐问题，修复见 Redox `54bcd759` | [1](redox.md#r-redox.ub.fs-meta) |
| 2A 扩展：多线程 fork | 主线程与工作线程发起的用例各通过两轮，覆盖信号掩码、定时唤醒、正 PID 等待和 join | 引导服务负责进程创建，回调顺序待验证 | [2](redox.md#r-redox.ub) |
| 2B RedoxFS | 八项独立测试，含六项内存盘用例，另有资源和请求分派验证 | 没有宿主 FUSE 挂载 | 0 |
| 3 文件服务 | 内核协议、离线重放、在线读写、双客户端权限和偏移、等待期间断开 | 未启动完整进程管理器，服务使用固定时间和内存盘 | 0 |
| 4 redox-os | 按 ID 记录 9 个 relibc 场景和各一个 ACID、os-test 场景 | 10 项来自默认清单，线程扩展用例单列。原件通过数仍为 0 | 0 |
| 5 机器 | 双核唤醒、IPI 和 TLB 应答，virtio 块设备完成与取消，AArch64 单核引导 | 设备使用板级测试驱动，AArch64 使用 KMiri 页表格式 | 0 |
| **合计** | 按首次暴露的独立根因计数 | 运行时 6 处，编译期 1 处 | **7** |

阶段 0 之前暴露三处运行时 UB。阶段 2A 接入原始 relibc 时，rustc 发现一处编译期 UB，KMiri 又在文件调用中发现一处运行时 UB。线程启动和 join 又各暴露一处运行时 UB。原始诊断、分析、修复与回归证据 见[适配期间的未定义行为](redox.md#r-redox.ub)。

下方实施记录按完成当时的状态保留。启动场景不计入 25 项内核单元测试。各行之间有重叠，例如阶段 4 会调用阶段 2A 的同一批程序，不能将行内数字相加。

三个新增子模块的测例类别、总数、已适配数量和 UB 分布见[子模块测例统计](redox.md#r-redox.coverage)。

## 基线与仓库分工
r[redox.roadmap.baseline]

合并上游内核 `6875d39e` 后，原有单测从 29 项变为 [25 项](redox.md)。本轮按改动定向复测 14 项。最初有三个启动入口，`boot` 验证内存、调度和定时唤醒，`user` 经 kmain 运行 12 步脚本，`program` 运行可选择的 Rust 程序。脚本验证 ENOSYS 后关机，Rust 程序经内核退出和 BSP 回收后关机。RedoxFS 的 8 项独立测试、8 项用户态等价场景和 4 项内核 scheme 场景分开统计。[请求记录](#r-redox.roadmap.schemes.record)、[文件服务重放](#r-redox.roadmap.schemes.replay)和[应答回送](#r-redox.roadmap.schemes.replies)合计为一个跨仓库的分步验证场景，另列统计。

下表记录制定计划时的本地提交。后三个仓库是 Redox 的子模块，分支均为 `kmiri`。下文按独立单测、引导场景和用户程序分别记录。

| 仓库与提交 | 负责的工作 | 第一个交付物 |
| --- | --- | --- |
| `Redox` · `kmiri-kernel` · `9044dbb3` | 内核、RMM、系统调用 ABI、调度和用户态入口 | 从固定脚本扩展到可选择的 Rust 用户程序 |
| `Redox/redox-os` · `faa3d6e5f` | Cookbook 配方、镜像配置、启动脚本与测试清单 | 构建来源清单和单项测试选择器 |
| `Redox/relibc` · `ab90e810` | C 接口、Redox 平台实现、运行时和上游测试判据 | `unistd/write` 的参数、返回值、输出与依赖对照 |
| `Redox/redoxfs` · `581378a` | 文件系统算法、磁盘后端和用户态文件服务 | 内存盘上的目录操作、事务提交和重新打开测试 |

聚合仓库的 `user-programs/kmiri-user` 提供 Rust 用户程序接口，`kmiri` 提供机器原语。优先在 Redox 的架构适配层和用户程序中完成接入。调度、权限、缺页和文件操作的决定仍由原实现作出。

## 顺序与依赖
r[redox.roadmap.order]

| 阶段 | 前置条件 | 能回答的问题 |
| --- | --- | --- |
| 0 · 固定来源与 ABI | 现有四个仓库 | 这次运行用了哪份内核、库和测试？ |
| 1 · 单核用户程序 | 0 | 用户任务能否根据上一步返回值继续运行并正常结束？ |
| 2A · relibc | 0 可盘点，1 后联调 | 哪些调用已进入 relibc 的 Redox 实现并到达内核？ |
| 2B · RedoxFS | 0 即可开始 | 不依赖挂载和内核启动时，文件系统能否持久保存变更？ |
| 3 · 用户态文件服务 | 1、2B，C 接口路径还需 2A | 用户请求能否经内核转发给文件服务并得到正确结果？ |
| 4 · 系统测试编排 | 1 后逐项接入 | 能否从上游清单选择单项，复现成功和失败？ |
| 5 · 多核与设备 | 多核依赖 1，块设备依赖 3 | 跨核唤醒、地址失效和设备完成是否能正确交接资源？ |

### 先证明构建来源
r[redox.roadmap.sources]

1. 记录四个提交、子模块指针、工作区改动、工具链、KMiri 版本、目标架构、特性、机器配置和种子。保留现有 [`kmiri.sh`][run] 的单项入口和命中数检查。
2. 检查 `redox-os/recipes/core/{kernel,relibc,redoxfs}/recipe.toml`。三个配方当前都指向 GitLab。为 KMiri 增加可选择的本地来源配置，在构建日志中核对实际源码路径、提交和产物。内核源码目录包含三个子模块，准备构建目录时排除嵌套仓库和构建缓存，避免递归复制。
3. 对照 [`Redox/syscall/Cargo.toml`][abi] 的 0.9.4、relibc 锁定的 Git 版 0.10.0 和 RedoxFS 直接依赖的 0.9.5。逐项比对调用号、参数顺序、错误码、结构大小及字段偏移、根能力编号和 scheme 消息格式。版本差异本身不能证明 ABI 不兼容。先记录实际差异，再决定是否需要局部补丁。

**验收**　每项结果能追溯到实际构建来源。在临时配置中指定一个不存在的本地来源，验证构建明确失败，不能静默回退。若接口不一致，只阻塞受影响的调用，独立内存盘测试继续推进。

### 从脚本引导到用户任务生命周期
r[redox.roadmap.lifecycle]

- 保留 `./kmiri.sh user` 作为对照。在 `user-programs/redox/` 增加首个 Rust 程序和选择入口，对接 [`src/startup/memory/kmiri/user.rs`][enter]。先读取引导元数据得到 debug 根能力，再使用打开操作返回的描述符。传给内核的缓冲区必须来自用户映射。
- 按 [`relibc/tests/unistd/write.c`][write-c] 的输入写出 `Hello World!` 和换行，核对字节数与输出。关闭后验证旧描述符不可用。再覆盖跨页部分复制、只读页和未映射页，核对返回值与实际写入范围。
- 追踪 Redox 的任务退出、父任务观察与资源回收。区分测试结束、任务退出和整机关机。让第二个任务重复申请资源，验证旧句柄失效、队列清理和可回收页恢复到稳定基线。

**验收**　同一条日志能串起能力来源、描述符、系统调用结果、退出原因和清理结果。错误返回、任务提前消失、超时或解释器报错均不能得到成功标记。

### 按 relibc 原有测试结构接入
r[redox.roadmap.libc]

以 [`tests/Makefile.tests.mk`][make-tests]、[`tests/Makefile.run.mk`][make-run] 的 `run-once` 和 `tests/expected/` 为准，按目标条件区分只检查退出、需要比对输出、需要交互输入的程序。先查清实际构建和运行的程序名，避免按 C 文件数估算覆盖率。

| 顺序 | 候选 | 验收重点 |
| --- | --- | --- |
| 1 | `unistd/write`、`time/gettimeofday` | 核对标准输出绑定和时间接口，记录是否实际进入 `src/platform/redox/` |
| 2 | `sys_mman/mmap` | 核对固定地址映射、中间一页解除映射后其余页仍可读写；权限负例另计 |
| 3 | `unistd/pipe` | 已验证 fork 的两条返回路径、描述符继承、消息、关闭顺序和 EOF。上游未调用 wait |

**验收**　分别统计 Rust 等价场景、实际执行的 relibc Rust 实现、原始 C 程序。KMiri 不执行用户态机器码。仅复现调用序列时只记为等价场景；若原始程序需要原生 Redox 环境，将其列为独立对照，保留原始输出和判据。宿主 Linux 后端结果单列。

### 独立验证 RedoxFS
r[redox.roadmap.filesystem]

从 [`redoxfs/src/dir.rs`][dir] 的 `test_append` 和 [`src/tests.rs`][tests] 的 `empty_dir` 开始。先核对特性和后端，默认特性包含 FUSE，现有部分测试使用稀疏文件和宿主时间。优先复用 [`src/disk/memory.rs`][memory] 的 `DiskMemory`，给定可复现的容量和时间。保留原始断言，单独记录改过后端的用例。

1. 建立空文件系统，创建目录和文件，写入跨块内容并提交。丢弃文件系统对象，用同一磁盘重新打开，核对目录项、长度和字节。
2. 覆盖同名创建失败、重命名、删除后查找失败以及空间不足。比较提交前后可见状态和可用空间，避免把缓存读回当作持久化证明。
3. 再选择目录树分裂和删除用例。[`tests/tests.rs`][mounted] 中使用 `with_mounted` 的测试依赖挂载或外部进程，独立列出。

**验收**　分别记录磁盘后端、是否经过挂载和是否启动 Redox。内存盘通过只证明文件系统逻辑。

### 让文件请求经过真正的 scheme
r[redox.roadmap.schemes]

先在内存盘上连接 [`Redox/src/scheme/user.rs`][scheme] 与 RedoxFS 的 [`scheme.rs`][files] 和 [`resource.rs`][resource]。先确认服务注册、消息队列、共享缓冲区、阻塞与唤醒所需的运行时。若服务暂时无法在 KMiri 用户程序内运行，保留未接入状态，协议测试单独报告。

**验收**　跟踪一次打开、写入、关闭、重新打开和读回，关联客户端描述符、内核请求、服务端资源和返回值。再验证两名客户端的独立文件偏移、无权限访问、服务断开后等待者得到错误且资源释放。加入 relibc 后复用同一数据和错误判据。

### 由 redox-os 管理测试来源和结果
r[redox.roadmap.runner]

以 [`config/auto-test.toml`][config] 的顺序为索引。第一批只选一个可复现的 ACID 场景、一个 relibc 场景和一个具备明确退出判据的 os-test 场景。分别检查 `recipes/tests/` 下的源码版和预编译版。ACID 与 Sortix os-test 的源码由外部配方取得，先固定版本和用例 ID，再统计分母。Cookbook 的 15 项宿主工具测试单列。

**验收**　支持按包和 ID 单独选择，零命中必须失败。每条记录包含上游 ID、执行方式、前置服务、输入、期望、实际结果、种子及日志位置。状态区分通过、失败、跳过、未接入和未运行。Rust 等价场景与上游原件分别计数，基准只比功能结果，解释器耗时不作为原生性能结论。

### 按独立依赖扩展机器能力
r[redox.roadmap.machine]

- **多核。** 将 [`rmm/src/kmiri.rs`][rmm] 的 BSP 页表根、[`schedule.rs`][schedule] 的空闲上下文和当前 CPU 查询改成每核状态。先做双核启动握手，再验证远端唤醒、IPI 投递和 TLB 失效应答。记录源核、目标核、任务 ID 和页表变化。单核模拟工作窃取仍单独计数。
- **设备。** 先确认 Redox 用户态块驱动和服务依赖是否齐备，再接 KMiri 的 virtio 块设备。用已知扇区内容验证提交、完成中断、读回和缓冲区归还，另测取消和失败。控制台输出和内存盘均不能代替 DMA 验证。
- **其他架构。** AArch64 的五项专属解析用例不包含启动。另行核对启动表、页表格式、异常入口和上下文布局，再按单核内存、调度、用户引导的顺序验证。

## 用户态适配五阶段的依赖与验收
r[redox.roadmap.userspace]

项目总路线图的阶段 1 和 2A 按内核任务与 relibc 划分工作。跨内核的分工见[原生用户态测试](../core-design/kernel-userspace.md)。这里沿着[原测试需要改多少代码](redox-userspace-support.md#r-redox.user.port.reuse)单独跟踪用户态支持，编号仅用于下表。前三行已有定向证据，后两行列出待验证的目标。

| 用户态阶段 | 技术依赖 | 验收标准 |
| --- | --- | --- |
| 1．TOML 重放 | Redox 引导页、用户映射、系统调用分派和脚本解释器 | 运行 `./kmiri.sh user`，核对内存、成功返回值、无效地址的 `EFAULT` 及控制台输出。仅记录脚本覆盖的内核行为。 |
| 2．Rust 直接调用 | 注册用户入口、保存和恢复 MIR 调用帧、用户内存访问及任务退出回收 | 选择 `--libc syscall` 运行 [write](redox-userspace-support.md#r-redox.user.write)。由 Rust 代码检查写入长度和关闭后的错误，核对两轮输出及任务退出。 |
| 3．原始 relibc | 库函数的 MIR、Redox 平台实现、线程控制块、用户缓冲区传输。文件场景还需要文件表和在线 RedoxFS。 | 用 `--libc original` 核对库入口、平台调用和内核请求。检查 `write` 的 `-1` 与 `EBADF`，并用 `ftruncate` 验证文件长度和读回内容。按测试 ID 与直接调用版本去重。 |
| 4．Rust 标准库与用户运行时 | 为目标标准库提供正确的 Redox 后端，接入启动、分配、线程局部存储、工作目录和描述符初始化。 | 先用一个调用 `std::fs::write` 和 `std::fs::read` 的小程序验证读写，再检查缺失文件的错误。跟踪请求进入 Redox 内核及文件服务，排除宿主文件系统代为完成操作。 |
| 5．原始 Rust 测试零修改 | 运行器能从固定的上游版本选取并构建原测试入口，按需准备参数、依赖和环境，采集程序输出和退出状态。 | 对照上游版本核对测试源码与辅助模块，确认构建输入未被替换。记录实际入口、执行的断言、输出与退出状态。逐项报告通过、失败和跳过的测试，不能从一个样例推断整个套件可运行。 |

**阶段 3 的当前结果。** [单项运行器的 11 个入口](redox-userspace-support.md#r-redox.user.library.coverage)中有 10 项调用 relibc。清单外的四线程用例单列为 pending，其余 9 项达到 L1，含[单线程管道测试](redox-userspace-support/fork.md#r-redox.user.fork.pipe)。ACID 原测试使用裸系统调用，保留相同接口。新增单调时钟和非法地址检查都要求参数与同一执行流的返回值匹配。映射测试还核对两次解除映射，管道测试区分子任务向 fd 4 的写入与父任务的标准输出。

**进程创建的进度和后续目标。** 优先以 relibc 的 C 测例为规范，使用 Rust 等价入口验证。参见 [ACID 的现状和后续接入条件](redox-userspace-support/acid.md#r-redox.user.acid.fork)。按[实现顺序与验收条件](redox-userspace-support/fork.md#r-redox.user.fork.order)逐项推进，前一项通过后再开始下一项。前两项已完成定向复测。[嵌套调用](redox-userspace-support/fork.md#r-redox.user.fork.stack)已在原始 relibc 和 Redox 内核上通过两轮，无子闭包的管道测试也已通过两轮，覆盖显式共享映射和私有写入，[主线程发起 fork](redox-userspace-support/fork.md#r-redox.user.fork.worker.join)已通过两轮，[四个工作线程并发发起 fork](redox-userspace-support/fork.md#r-redox.user.fork.worker.futex)也已通过两轮复测，等级待审。下一项是[验证 pthread_atfork](redox-userspace-support/fork.md#r-redox.user.fork.hooks)，包括进程级注册、顺序、继承和失败处理。

建议先用一个文件读写场景贯通第四阶段，再选择依赖相同的上游 Rust 测试验证第五阶段。若仍需把测试里的标准库调用改成 `UPtr` 或直接系统调用，应记录被替换的代码及实际覆盖路径。

## 交付与回归
r[redox.roadmap.delivery]

每个阶段按行为提交，先更新对应 fork，再记录 Redox 的子模块指针和聚合仓库指针。对 UB 修复保留原始诊断、原因、修复分析及同参数复测结果。每次只运行受影响模块的定向用例和类型检查；修改机器接口时对 Redox 单独执行两项移植审计。涉及外部镜像、交互环境或挂载的测试保持独立，不因本地缺少环境而计为通过。

## 实施记录
r[redox.roadmap.progress]

### 独立工作区与构建前置条件（已完成）
r[redox.roadmap.workspace]

内核 `0f3bc50f` 排除三个独立 Cargo 工作区，解决 RedoxFS 从子目录构建时误入父工作区的问题。RedoxFS `7bd70e7` 修复无默认特性时的 alloc 导入和依赖 std 的磁盘后端。分别在 RedoxFS 运行 `cargo check --locked --lib --no-default-features` 以及追加 `--features std,log`，两者通过。内核 `1c29ce6d` 清理 RMM 和启动内存模块的未使用项，`cargo check --locked -p rmm --features kmiri` 和 `cargo check --locked --bin kernel` 通过，内核仍有既有警告。此处没有运行挂载服务。

### 固定本地来源（已完成，尚未构建发行版镜像）
r[redox.roadmap.local-sources]

在 Redox 中执行 `python3 redox-os/scripts/kmiri-sources.py /绝对路径/新目录`。先初始化 relibc 的 dlmalloc-rs 和 openlibm 子模块。工具校验六份源码与父仓库指针一致，按提交导出，记录 `sources.json`，仅改导出树中的三份配方。工作区改动不会被打包。验证了内核导出树没有子仓库和 target，指定不存在的根目录时在创建输出前失败。对导出的内核执行 `cargo check --locked --offline --bin kernel --message-format=json`，编译产物记录指向导出的 Cargo.toml。尚未证明 Cookbook 已构建并使用三个成品。

### 对照系统调用接口并同步内核
r[redox.roadmap.kernel-sync]

从 GitHub 的 [redox-os/kernel master][kernel-upstream] 合并 101 个提交，合并点为 `7fabd60a`。内核 syscall 从 0.9.4 更新到 0.10.0。原内核只分派六参数的 `SYS_OPENAT_INTO`，两个新调用方使用五参数的 `SYS_OPENAT_INTO2`。上游现有分派器从第三个参数的低 16 位取路径长度、按 `O_FCNTL_MASK` 取标志，第五个参数指定目标描述符。两个控制台用例均已切换，旧常量仍存在，旧入口不再分派。

在 Redox 目录运行 `python3 tools/check-abi.py`。本次内核、relibc 锁定的 Git 版 0.10.0 与 RedoxFS 锁定的 0.9.5 在 x86_64 上的 22 项结果一致，涵盖调用号、错误码、根能力、时间与 scheme 队列的大小、偏移和操作码。该探针不执行 C 程序，也不证明所有 scheme 操作兼容。

### 目录追加和内存盘持久化（两项通过）
r[redox.roadmap.filesystem.reopen]

在 `Redox/redoxfs` 中运行 `./kmiri.sh dir` 命中上游 `dir::test::test_append`，运行 `./kmiri.sh reopen` 命中新加的 `reopen_after_rename_and_delete`。每条命令要求恰好通过一项。两项均用 Tree Borrows、种子 0、std 和 log 特性，不启动内核，也无需挂载。第二项还通过原生 Rust 定向测试。

8 MiB 的 DiskMemory 上创建目录和文件，重复创建返回 EEXIST 且可用块计数不变。跨块写入 13 字节并改名，首次重开检查旧名消失、新文件大小和内容，删除后再次重开检查 ENOENT。KMiri 在 256 MiB 中预留高端 128 MiB 供解释器分配磁盘和事务缓冲区。空间不足、服务进程与块设备另行验证。

### 空间不足和目录树变更（四项通过）
r[redox.roadmap.filesystem.space]

在 `Redox/redoxfs` 分别运行 `./kmiri.sh empty`、`./kmiri.sh split`、`./kmiri.sh delete`。三个上游测试保留原断言，KMiri 使用 8 MiB 内存盘和固定时间，原生仍使用稀疏文件。分别检查空目录及 ENOENT、从零级拆分为一级 H-tree、删除最后一个目录项。

新增 `./kmiri.sh space` 在只有 64 个额外块的内存盘上创建未提交文件，耗尽可分配块。检查 ENOSPC、事务回滚和重开后的空闲块计数，并确认文件未出现。该项原生与 KMiri 均通过。阶段 2B 合计通过 6 项，其中原有 4 项、新增 2 项。均未挂载，未经过文件服务或 Redox 内核。

### 按 relibc 的 Makefile 清点候选程序
r[redox.roadmap.libc.inventory]

在 `Redox/relibc/tests` 执行 `make -f Makefile.kmiri.mk`，可追加 `IS_STATIC=1` 或 `CASE=unistd/write`。选择不存在的名字会失败。该目标只展开原有清单，不构建和执行 C 程序。

| Redox 配置 | 二进制路径 | 去重名称 | run 比对输出 | run 只查状态 | 交互 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 默认，包含部分静态变体 | 324 | 316 | 208 | 116 | 0 |
| 纯静态 | 314 | 314 | 198 | 116 | 0 |

两行覆盖范围重叠。原始 `run-once` 检查预期文件时只移除 `bins_dynamic/`，因此 `unistd/write` 和 `unistd/pipe` 的动态版会比对输出，静态版只检查状态。`time/gettimeofday` 和 `sys_mman/mmap` 都只检查状态。Redox 条件排除依赖 expect 的 getpass。原始 C 用例执行数仍为 0。

`unistd/write.c` 用标准输出写入 13 字节，期望文件为 [`tests/expected/unistd/write.stdout`][expected]。Redox 的 [`Sys::write`][pal] 检查描述符转换，再经 [`redox_rt::sys::posix_write`][posix] 和信号包装调用 `syscall::write`。直接发出系统调用的 Rust 用户程序只能计为等价场景。

### Rust 控制台和首次任务退出（已通过）
r[redox.roadmap.lifecycle.console]

内核 `b058f721` 的 `./kmiri.sh program` 通过。见[用户程序与退出判据](redox-userspace-support.md#r-redox.user.program.lifecycle)。匹配 relibc 原始 stdout 文件的 Rust 等价场景 1 项。新内核的 Kstack 析构会检查活动栈，`e422e224` 通过当前 KMiri 栈上一个局部变量的地址保留这一检查。单次回收已验证，重复申请与稳定页数仍需单独核对。

### 重复引导和回收（已通过）
r[redox.roadmap.lifecycle.cleanup]

`./kmiri.sh program` 现在在同一次启动中依次运行两个任务。实测任务 2 和 3 均正常退出，退出后都占用 277 帧。每次打开前 fd 1 都返回 EBADF，随后都能重新分配、写入 13 字节并关闭。两次均检查任务的队列键、定时唤醒字段、本地和 IPI 唤醒列表、可运行数、地址空间与最后一个强引用。帧数比较使用第一次退出后的实测值，未硬编码 277。退出由 BSP 观察并回收，用户进程的父子关系与 wait 仍未覆盖。

### scheme 消息与映射参数对照（已通过，服务未接入）
r[redox.roadmap.schemes.abi]

`python3 tools/check-abi.py` 扩展到 47 个具名字段，三份 syscall 定义一致。新增项包括 Map 大小、偏移与保护位，Sqe/Cqe 中的标记、操作码和返回值布局，以及 OpenAt、Close、Cancel、Call、RespondRegular 和 RespondWithFd 的编号。出现差异时打印字段名和两侧值。

RedoxFS 的 [`src/mount/mod.rs`][mount] 仅在 Redox 目标启用 `mount/redox`，当前 Linux 无 FUSE 构建选择 stub。实际服务还依赖 `Socket::create`、`register_sync_scheme`、请求循环、libredox 和进程运行时。内存盘测试和 ABI 对照都未调用这个服务，不能据此认定内核已经能从 RedoxFS 打开文件。

### 三个 relibc 等价场景（已通过）
r[redox.roadmap.libc.scenarios]

在 Redox 目录分别执行 `./kmiri.sh program` 并追加下表中的 ID。每个 ID 运行两次任务，调度、缺页和文件操作进入原生内核。执行的是 KMiri Rust 程序，未链接 relibc。原始 C 和实际 relibc 平台实现各执行 0 项。

| ID | 验证结果 |
| --- | --- |
| `relibc/unistd/write` | 两次各写入 13 字节，逐行比对原始 stdout 文件，关闭后 EBADF |
| `relibc/time/gettimeofday` | CLOCK_REALTIME 成功，纳秒字段在范围内，按平台实现换算的微秒小于一百万 |
| `relibc/sys_mman/mmap` | 在 0x200000000 起依次固定映射 1 页和 4 页，写入确定性字节，解除第二段的第二页后向该页复制返回 EFAULT，两侧内容保留且可改写，解除五页后首地址也返回 EFAULT |

mmap 原程序打印的第二段长度为 3 页，实际请求 4 页。这里按实际参数验证，未复现 rand 和忽略结果的 madvise。管道用例的继承和关闭在[管道测试](#r-redox.roadmap.libc.pipe)中另行验证。

### 从 auto-test 选择单项（首批已通过）
r[redox.roadmap.runner.selection]

在 Redox 目录运行 `python3 redox-os/scripts/kmiri-case.py relibc/unistd/write /新建的结果目录`。最后一个参数指定尚不存在的目录，产生 `result.json` 和 `console.log`。支持上表三个 ID 及以下两项。

| ID | 上游版本与判据 |
| --- | --- |
| `acid/efault` | ACID `7bac8bcf` 的 [`src/memory.rs`][acid-memory]，向 fd 1 传入 0xdeadbeef 和 0xfeedface，返回 EFAULT |
| `os-test/basic/time/clock_gettime` | Sortix `a9a7b87c` 的 [`basic/time/clock_gettime.c`][sortix-time]，单调时钟调用成功、秒非负、纳秒小于十亿且非负 |

按 [`config/auto-test.toml`][config] 关联 runner 和两种配方，记录上游版本、输入、判据、种子、工具链、工作区状态、运行结果和日志。未知 ID 返回 2，1 秒超时试验记录失败和退出码 124，显式 `--skip 原因` 单独标记。首次验证中三个 ID 经 Python 运行器执行，ACID 和 mmap 直接使用相同的内核单项入口。五项都是等价场景，不统计为原始发行版测试。

### 分离平台参数转换（Redox 目标类型检查通过）
r[redox.roadmap.libc.conversions]

relibc 的 [`src/platform/redox/calls.rs`][calls] 由原有平台入口调用，负责描述符检查、时间换算、映射参数与长度校验。信号包装、时区输出和原生系统调用仍在原平台路径。在 relibc 目录执行 `cargo +nightly-2026-07-21 check --locked --lib --target x86_64-unknown-redox -Zbuild-std=core,alloc`。此处使用本机已有的 7 月工具链，11 月 KMiri 工具链已移除 redox-rt 所用的 core::intrinsics::abort，不能直接检查整个 relibc。

### KMiri 执行共享的 relibc 平台代码（3 项通过）
r[redox.roadmap.libc.shared]

再次用 [`redox-os/scripts/kmiri-case.py`][runner] 选择 `relibc/unistd/write`、`relibc/time/gettimeofday` 和 `relibc/sys_mman/mmap`。三次均返回 0，各有两次任务退出，回收后都为 277 帧。用户程序现在编译 relibc 的同一份 calls.rs。附加判据包括负描述符在调用前返回 EBADFD，关闭后的描述符由内核返回 EBADF；时间读取失败传播 EFAULT；零长度和长度溢出分别返回 EINVAL 和 ENOMEM，非匿名映射保留文件描述符与偏移。

这是原有三个等价场景的覆盖加深，不增加用例总数。共享代码实际运行了，但底层传输仍由 kmiri-user 操作用户映射，未执行 C 入口、完整的 Pal 调用链或 redox-rt 的信号包装。

### 直接运行 RedoxFS 的 FileResource（已通过）
r[redox.roadmap.filesystem.resource]

`Redox/redoxfs` 中的 `./kmiri.sh resource` 命中 `independent_file_handles`。原生定向测试和 KMiri 均通过。原始资源实现的系统时钟在隔离环境下不可用，因此从挂载层提供时间，生产路径仍用 SystemTime，测试固定为纪元后 2 秒。三个句柄检查读写权限、追加忽略指定偏移、定点写入、重新打开后的 `abZdef` 及 EOF。这里直接调用资源方法，尚未走服务注册或内核转发。

### RedoxFS 请求分派（已通过）
r[redox.roadmap.filesystem.dispatch]

运行 `./kmiri.sh scheme`（在 Redox/redoxfs 目录）。构造带唯一 tag 的 Sqe，经过 redox-scheme 0.12 的 Request 解码、handle_sync、FileScheme 与实际内存盘事务，核对 Cqe 的 tag、返回类型、错误码与 POSITIONED 标志。创建 0600 文件，重复独占打开得到 EEXIST，另一用户打开得到 EACCES。写入、关闭、旧句柄 EBADF 和重开读回均符合预期。两个新句柄按不同偏移分别读回 `ox` 和 `re`。

本用例没有内核进程管理器或套接字，依赖凭据查询的 unlinkat 明确返回 ENODEV。Redox 目标的原生挂载层仍打开真实能力，`cargo +nightly-2026-07-21 check --locked --lib --no-default-features --features std,log --target x86_64-unknown-redox -Zbuild-std=std,panic_abort` 通过。原版 redox-scheme 将 Sqe 的整数字段解码为指针时，Tree Borrows 提示可能漏检来源问题。保留该提示，未关闭隔离或别名检查。

### 内核服务套接字生命周期（已通过）
r[redox.roadmap.schemes.socket]

在 Redox 目录运行 `./kmiri.sh program scheme/socket`。从引导页读取管理能力，先检查错误的创建参数返回 EINVAL，再创建服务套接字。非阻塞空读返回 EAGAIN。复制资源 37 的描述符，第一次关闭不产生消息，最后一次关闭只收到一条 64 字节的 CloseMsg。断开服务后读和关闭返回 ENODEV，再访问已关闭的描述符返回 EBADF。两轮退出后均占用 277 帧。本场景由同一个用户任务持有服务和资源描述符。

### 补全单项运行记录的输入摘要
r[redox.roadmap.runner.inputs]

`result.json` 保留原有字段，并在 sha256 下按聚合仓库相对路径记录构建配置、锁文件、选择器、auto-test 清单、共享的 calls.rs 和两个用户程序 crate 的源码。以 `relibc/unistd/write` 和 `--skip metadata` 定向检查了 skipped 状态及 ipc.rs、calls.rs、kmiri-user/src/lib.rs 的摘要。此项只验证记录格式，不计为用户程序通过。

### 单客户端跨地址空间读写（已通过）
r[redox.roadmap.schemes.client]

`./kmiri.sh program scheme/ipc` 让客户端以根 fd 2 打开 note，获得 fd 3。服务端从内核套接字收到 OpenAt，用原 tag 回复资源 41。客户端写入 redox 并关闭，重开同一路径得到资源 42，读回 5 字节，再关闭文件及根。两个上下文经调度器阻塞和唤醒，每轮都正常回收，帧数均为 277。首次完整运行期间修改了启动脚本，导致内核退出后 Bash 读取脚本尾部出错，随后用固定版本的脚本重跑两轮，命令退出码 0。

服务端为五字节内存记录，不包含 RedoxFS。客户端的启动与根描述符交接由测试入口管理，详见[用户程序入口](redox-userspace-support.md#r-redox.user.service.ipc)。本阶段还定向复测了调度器的 test_work_stealing，1 项通过。原生内核类型检查通过，架构专用函数和重复状态整理后，原有 dead_code 警告从 16 条减少为 9 条。

### 两个客户端独立读取与逆序应答（已通过）
r[redox.roadmap.schemes.offsets]

在 Redox 目录运行 `./kmiri.sh program scheme/offsets`。两个客户端共享根描述符，各自使用独立地址空间和文件表。先请求 deny，服务端返回 EACCES，再分别打开 note。服务端等两条请求都到达后检查 tag 不同，逆序回复。两个资源各自收到偏移 0 和 2 的读取请求，两个客户端都依次读回 re、do。两个文件资源各关闭一次，共享根只收到一次 CloseMsg。两轮共六次正常退出，回收后均为 277 帧，命令退出码 0。

拒绝由测试服务端按路径指定，验证内核错误传播。真实权限判定见[RedoxFS 请求分派](#r-redox.roadmap.filesystem.dispatch)。本用例验证两个客户端独立读取，写入和重开由[单客户端测试](#r-redox.roadmap.schemes.client)验证。

### 服务关闭时唤醒正等待打开的客户端（已通过）
r[redox.roadmap.schemes.disconnect]

运行 `./kmiri.sh program scheme/disconnect`。服务端收到 OpenAt 并确认路径后直接关闭套接字，不写 Cqe。修复前客户端没有从系统调用返回，BSP 回收服务端时触发 `assertion failed: weak.upgrade().is_none()`。这是内核测试断言，未出现解释器 UB 诊断。

内核提交 `5a59ec6f` 修改了原生 scheme 的关闭逻辑。等待者持有 UserInner 的强引用，原先只有成功取得唯一所有权才进入清理。现在关闭套接字时在队列锁内标记断开，阻止新调用入队，将普通等待请求置为 ENODEV 并唤醒调用者，在锁外释放随请求传递的描述符。两轮客户端均收到 ENODEV，关闭未分配的 fd 3 得到 EBADF，关闭失效根得到 ENODEV。四个任务正常退出，两轮均为 277 帧，退出码 0。

本次验证覆盖单核普通 OpenAt 等待。未覆盖文件映射请求、调用者被终止后已移交给服务端的映射或多核抢占。此时内核 IPC 和 RedoxFS 分派分别运行，后续在线联调见[在线读写](#r-redox.roadmap.schemes.live)。

### 补齐文件服务的 ABI 对照（62 个字段一致）
r[redox.roadmap.schemes.file-abi]

在 Redox 目录运行 `python3 tools/check-abi.py`。对照当前内核、relibc 与 RedoxFS 锁定的 syscall 定义，补入 15 项，包括服务发布用的 NewFdParams 布局、复制描述符与非阻塞设置、独占创建标志、POSITIONED、CloseMsg 和错误码。三份输出均为 62 项，字段名和值相同。该结果只覆盖列出的 x86-64 接口。

### 记录内核实际发出的请求（已通过）
r[redox.roadmap.schemes.record]

在 Redox 目录执行 `./kmiri.sh program scheme/record > /tmp/redox-requests.log`。客户端独占创建 0600 文件 note，写入 redox，关闭再重开，校验读回内容。服务端通过调试描述符输出接收到的 Sqe。每条记录包含 64 字节消息和 5 字节输入区，路径和写入数据来自映射，地址字段清零，读取请求的输入区全零。两轮各收到 OpenAt、Write、CloseMsg、OpenAt、Read、CloseMsg、CloseMsg，回收后均为 277 帧。这里仍由测试服务端应答。

### 向 RedoxFS 重放内核请求（已通过）
r[redox.roadmap.schemes.replay]

在 Redox 目录执行 `./redoxfs/kmiri.sh replay /tmp/redox-requests.log > /tmp/redox-replies.log`。每轮新建 8 MiB 内存盘。检查请求顺序、长度、标志、路径、偏移和输入内容，再将临时地址绑定到本地切片，将资源 37、41、42 对应到 FileScheme 实际分配的句柄。保留内核的操作码、tag 和调用者字段。每轮得到打开句柄 2、写入 5 字节、重开句柄 3、读回 5 字节以及内容 redox。CloseMsg 无须应答。两轮四条 Cqe 及读回数据逐字节相等，输出其中一轮供内核复验。

缺少成功退出、重复拼接或长度错误的日志在启动前被拒绝。把首轮写入改为 redoy 后，定向测试在输入字节断言处失败。原有 scheme_roundtrip 和正常重放各命中 1 项并通过。redox-scheme 0.12 的整数转指针提示仍保留。此处通过编译时环境传递固定长度样本，未开放解释器的宿主文件访问。

### 将 RedoxFS 应答送回内核（已通过）
r[redox.roadmap.schemes.replies]

在 Redox 目录执行 `./kmiri.sh program scheme/replies /tmp/redox-replies.log`。服务端验证每个请求的 tag 和参数，把记录中的 Cqe 写入服务套接字。后续请求里的资源号必须等于 RedoxFS 实际返回的句柄。服务端不缓存写入数据，Read 的内容来自上一步 RedoxFS 的输出。客户端两次都读回 redox，四个任务正常退出，回收后均为 277 帧。缺失、重复应答及未成功结束的日志均在启动前被拒绝。

### 固定单项运行器的脚本输入（已通过）
r[redox.roadmap.runner.script]

单项测试运行期间修改 kmiri.sh 会让 Bash 在内核正常退出后读到错位的脚本尾部，曾导致 relibc/unistd/write 输出两次 Hello World! 后仍以语法错误结束。redox-os 的 scripts/kmiri-case.py 现在只读取一次脚本，计算两处摘要并把同一份内容交给 Bash，保留原脚本名和参数。定向检查确认只读取一次，两个摘要一致，显式跳过仍记为 skipped。再次运行 relibc/unistd/write，记录为 passed，退出码 0，输出两次 Hello World!，两轮回收后均为 277 帧。快照仅覆盖启动脚本，编译源码仍取自工作区。

### 管道继承、阻塞读取和 EOF（等价场景已通过）
r[redox.roadmap.libc.pipe]

在 Redox 目录运行 `python3 redox-os/scripts/kmiri-case.py relibc/unistd/pipe 新结果目录`。父任务从 Pipe 根打开读端，复制 write 端。测试入口调用内核 FdTbl::try_clone 为子任务建立独立文件表，两端共享原文件描述。父任务关闭写端并请求读 19 字节，子任务关闭读端、写入 12 字节并关闭写端。父任务读到 Hello World!，其余八字节保持为零，再读得到 EOF。两次输出都与 tests/expected/unistd/pipe.stdout 相符，两轮退出后均为 277 帧。

系统调用对照版的子任务使用新映射和指定的 Rust 入口，写入调用复用 relibc 参数检查。没有执行 C 程序或完整的 fork，BSP 观察两个任务退出。原始 pipe.c 也没有调用 wait。加上 `--libc original` 后，父任务调用 relibc 的 `fork`，子任务从同一调用点恢复。两轮分别返回子任务号 3 和 5，回收后均为 277 帧。

### 双核启动、远端唤醒与 TLB 应答（已通过）
r[redox.roadmap.machine.smp]

在 Redox 目录运行 `./kmiri.sh smp`，x86-64 双核，种子 0。每核使用独立的 PercpuBlock、页表根记录与空闲上下文。CPU 1 从继承的根启动，建立 Redox 空闲任务并完成握手。CPU 0 把任务 3 加入 CPU 1 的跨核唤醒队列。IPI 处理入口排空原生队列，CPU 1 调度该任务并切换地址空间，CPU 0 的根保持不变。CPU 0 发起定向 TLB 失效，CPU 1 经原生处理函数刷新并使该地址空间的 tlb_ack 增加一次，任务阻塞后 CPU 1 恢复空闲页表。命令退出码 0。

当前只配置两个 CPU，验证唤醒和 TLB 两种来源，尚未验证带缓存的旧翻译或多种抢占交错。原生内核类型检查通过，仍有 9 项既有 dead_code 警告。

### 服务的私有堆和确定性磁盘（已通过）
r[redox.roadmap.schemes.heap]

KMiri 的 `user-flow-heap` 验证分配跨系统调用可用，`user-flow-foreign-heap` 验证另一执行流不能释放这块内存。RedoxFS 的用户服务和独立测试共用请求分派。用户任务不能访问宿主随机源的全局缓存，故仅在 Miri 的未加密测试盘格式化入口指定固定卷标识。原生 `reopen_after_rename_and_delete` 和 Miri `scheme_roundtrip` 均通过。后者仍报告 redox-scheme 0.12 的整数转指针警告。

### 在线 RedoxFS 单客户端读写（两轮通过）
r[redox.roadmap.schemes.live]

`./kmiri.sh program scheme/live` 同时运行服务和客户端。客户端在根描述符 2 下独占创建 `note`，得到描述符 3，写入 `redox` 后关闭，重新打开读回相同的五个字节。服务从套接字 1 读取 64 字节请求，在私有缓冲区调用 FileScheme，再按原 tag 回送 16 字节应答。关闭通知不回包。两轮共四个任务正常退出，每轮回收后为 277 帧。

### AArch64 单核启动与用户引导（已通过）
r[redox.roadmap.machine.arm]

`./kmiri.sh arm-boot` 使用 AArch64 目标的内核 MIR。v1 启动表第 13 项给出单根四级页表，RMM 按 KMiri 的 x86-64 描述符格式管理映射。实测页别名、解除映射、帧回收复用、堆、上下文恢复和定时唤醒通过。入口函数指针与 InterruptStack 分开保存，栈顶保持 16 字节对齐。停滞检测与单调时钟共用 KMiri 的纳秒计时。

`./kmiri.sh arm-user` 经过 kmain，通过 12 步脚本。ARM 额外发布 Dtb 能力，元数据共有 11 项。系统调用号写入 x8，参数写入 x0 至 x5，与 EL0 异常处理共用调用路径，从 x0 取得结果。该验证不执行异常向量汇编、原生 TTBR0/TTBR1 页表切换或从核跳板。AArch64 原生类型检查通过，原有设备初始化路径仍有可变静态引用和未使用项警告。

### virtio 块设备（已通过）
r[redox.roadmap.machine.block]

`./kmiri.sh block` 选择 KMiri 板级最小驱动。当前四份源码没有完整的发行版用户态块驱动及配套服务。本测试由 Redox 映射引导表中的 MMIO 窗口，向设备提交伙伴分配器的一帧。设备有 8 个扇区，每次通知延迟 100000 ns。重置队列取消对扇区 1 的写入后，核对原有 512 字节均为绝对字节偏移模 251。扇区 3 写入后清空缓冲区再读回。读取扇区 8 返回 IOERR，首字节保持不变。四次完成均确认中断线 16，解除 DMA 映射并归还帧后占用恢复。该测试独立于在线服务的内存盘。

### 双客户端权限、独立偏移与 relibc（两轮通过）
r[redox.roadmap.schemes.readers]

`./kmiri.sh program scheme/live-offsets` 由服务以 UID 0 创建 0644 的 note 和 0600 的 deny。UID/GID 1000 和 1001 分别通过真实请求收到 EACCES，随后各自打开 note，连续读到 re、do。两轮共四次拒绝，六个任务正常退出，每轮清理后均为 277 帧。单客户端与双客户端均已复测，读写复用 relibc 平台转换，负描述符读取返回 EBADF。用户地址复制和系统调用仍由 kmiri-user 承担。relibc 的 x86_64-unknown-redox 库类型检查通过。

### 用户堆隔离的错误判据（已通过）
r[redox.roadmap.schemes.isolation]

子执行流尝试读取另一执行流的私有分配时，KMiri 现在明确报告 `access to the private heap of another user flow`。定向复测覆盖私有堆读、释放、系统调用返回后继续使用，以及误读内核对象，合计四项。机器配置另验证了零字节、非整页 17 字节和超出 128 MiB 总内存的 256 MiB 栈均被拒绝。

### 在线服务断开（两轮通过）
r[redox.roadmap.schemes.live-disconnect]

`./kmiri.sh program scheme/live-disconnect` 创建 RedoxFS 卷并发布根能力。服务收到 note 的 OpenAt，检查根资源编号和路径后直接关闭套接字，不回送完成消息。等待者收到 ENODEV，关闭未安装的 fd 3 得到 EBADF，关闭已失效的根能力得到 ENODEV。两次启动各回收两个任务，均剩 277 帧。这一项验证等待和清理，不把未执行的文件打开计为成功。

### 内核栈回收检查与原生构建
r[redox.roadmap.machine.stack]

AArch64 的脚本入口在 ENOSYS 后关机，Rust 程序还会回收任务。第一轮 Rust 程序退出时，Kstack::drop 读栈指针触发 `unsupported operation: inline assembly is not supported`。这个保护只比较地址范围。两个架构在 KMiri 下共用当前解释器栈中局部变量的地址，原生内核仍读取硬件栈指针。两种原生目标的内核类型检查均通过。

x86-64 构建保留 9 项既有未使用代码警告。AArch64 构建有 52 项警告，其中 21 项涉及原生 IRQ_CHIP 可变静态引用，另 31 项为未使用代码。原生中断控制器的同步需要单独验证。KMiri 的定向启动不能验证真实中断控制器，也没有通过关闭 lint 来消除这些警告。

### AArch64 Rust 程序和双核复测（已通过）
r[redox.roadmap.machine.arm-console]

`./kmiri.sh arm-console` 保留 AArch64 目标并加载 Rust 控制台程序。任务 2、3 分别输出一行 Hello World!，跨页时钟复制在第二页返回 EFAULT，首段内容已写入。两轮均经原生任务退出和内核栈回收，各剩 277 帧。复测 x86-64 的 `./kmiri.sh smp`，CPU 0 到 CPU 1 的任务 3 远端唤醒与 TLB 应答均通过。Redox 专项移植审计无未归类项，公共适配层无未豁免的架构依赖。

### 在线文件同步与截断（两项通过）
r[redox.roadmap.libc.sync]

`relibc/unistd/fsync` 和 `relibc/unistd/ftruncate` 各自启动 Redox 内核并运行两轮客户端和服务。
两轮均检查任务退出和帧计数。两项使用与上游相同的成功返回判据，另检查文件内容、长度和 EOF，
详见[文件测试运行方法](redox-userspace-support.md#r-redox.user.service.files)。这两项按 relibc 等价场景计数，不增加独立 RedoxFS 测试数量。

首次并行运行时，两个日志均显示 13 字节路径和两次设置长度，实际都执行了 ftruncate。两个 ID 共用构建目录，复测时串行执行，分别核对 100 字节和 5 字节的读回轨迹。两项各跑两轮，每轮结束均剩 277 帧。

首次短读检查在返回 100 后触发断言。用户请求 101 字节，内核曾把临时页中的整个请求区间复制回去，覆盖了第 101 字节的哨兵。现在 `UserScheme::kreadoff` 根据实际读到的字节数限制首尾临时页的回填，EOF 和错误时不回填，直接映射的整页保持原有处理。复测保留哨兵并检查 EOF 时缓冲区不变。这是读回范围错误，未出现 KMiri UB 诊断。

### relibc 文件创建与描述符复制
r[redox.roadmap.libc.dup]

`relibc/fcntl/create` 经过内核打开、写入和关闭路径，在线 RedoxFS 保存文件。重新打开后两轮均读回 13 字节，再读返回 0。该场景计入 relibc，未增加 RedoxFS 独立测试数。

`relibc/unistd/dup` 检查共享偏移、原描述符关闭后的读取和描述符 1 的写入。客户端显式指定目标编号。两项串行运行，每项两轮共退出四个任务，每轮结束后均为 277 帧。

[abi]: https://github.com/KMiri-rs/Redox/blob/a91869e2d487528a5b8be21a6845c4d58d9c9cd4/syscall/Cargo.toml
[acid-memory]: https://github.com/redox-os/acid/blob/7bac8bcf0f4022f5de4b9ab0cd6dcd306d464f2e/src/memory.rs
[calls]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/src/platform/redox/calls.rs
[config]: https://github.com/KMiri-rs/redox-os/blob/f3d93d17f7bb3ea4d7a944d4f74c4918d46fa268/config/auto-test.toml
[dir]: https://github.com/KMiri-rs/redoxfs/blob/9b63b194aec7b703c1c977f5b2dcae57f29542ae/src/dir.rs
[enter]: https://github.com/KMiri-rs/Redox/blob/a98d43ba3f39a7607cad38b1f34664ba38b4aa25/src/startup/memory/kmiri/user.rs#L71-L148
[expected]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/tests/expected/unistd/write.stdout
[files]: https://github.com/KMiri-rs/redoxfs/blob/9b63b194aec7b703c1c977f5b2dcae57f29542ae/src/mount/redox/scheme.rs
[kernel-upstream]: https://github.com/redox-os/kernel/commit/6875d39e34c18c9be0730c878116767d1e573ba7
[make-run]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/tests/Makefile.run.mk
[make-tests]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/tests/Makefile.tests.mk
[memory]: https://github.com/KMiri-rs/redoxfs/blob/9b63b194aec7b703c1c977f5b2dcae57f29542ae/src/disk/memory.rs
[mount]: https://github.com/KMiri-rs/redoxfs/blob/9b63b194aec7b703c1c977f5b2dcae57f29542ae/src/mount/mod.rs
[mounted]: https://github.com/KMiri-rs/redoxfs/blob/9b63b194aec7b703c1c977f5b2dcae57f29542ae/tests/tests.rs
[pal]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/src/platform/redox/mod.rs#L1969-L1973
[posix]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/redox-rt/src/sys.rs#L59-L70
[resource]: https://github.com/KMiri-rs/redoxfs/blob/9b63b194aec7b703c1c977f5b2dcae57f29542ae/src/mount/redox/resource.rs
[rmm]: https://github.com/KMiri-rs/Redox/blob/a91869e2d487528a5b8be21a6845c4d58d9c9cd4/rmm/src/kmiri.rs
[run]: https://github.com/KMiri-rs/Redox/blob/a98d43ba3f39a7607cad38b1f34664ba38b4aa25/kmiri.sh
[runner]: https://github.com/KMiri-rs/redox-os/blob/c531f3fbc948224e780003f8ece2e2ac15589a83/scripts/kmiri-case.py
[schedule]: https://github.com/KMiri-rs/Redox/blob/a91869e2d487528a5b8be21a6845c4d58d9c9cd4/src/startup/memory/kmiri/schedule.rs
[scheme]: https://github.com/KMiri-rs/Redox/blob/a91869e2d487528a5b8be21a6845c4d58d9c9cd4/src/scheme/user.rs
[sortix-time]: https://gitlab.com/sortix/os-test/-/blob/a9a7b87cc1f3b24e4f42c724ee1bb7f686157134/basic/time/clock_gettime.c
[tests]: https://github.com/KMiri-rs/redoxfs/blob/9b63b194aec7b703c1c977f5b2dcae57f29542ae/src/tests.rs
[write-c]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/tests/unistd/write.c
