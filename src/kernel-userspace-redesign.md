# 解释执行内核系统库与用户态测试的重新设计
r[userspace-redesign.overview]

KMiri 之所以能在不模拟完整硬件的前提下解释运行多个 Rust 内核，核心在于[核心设计](core-design.md#r-core.approach)确立的 **Mirch 伪 CPU 架构**：内核仅替换薄薄一层 `arch/kmiri`，其余页表管理、物理页帧分配器、调度器与协议栈原样编译，并通过“页表翻译 + 伪物理页帧 + Miri 对象记账”直接运行。

[现状评估](core-design/kernel-userspace-review.md#r-kernel-userspace-review.bottlenecks)表明，当前用户态与 `relibc` 适配之所以在覆盖面和可维护性上遇到天花板，根本原因是用户态偏离了 Mirch 原则：用户程序被当作 `#![no_std]` 库静态编进内核二进制、用户堆与栈落在页表之外的解释器私有内存、系统调用缓冲靠 `0x1700` 单页槽手工搬运、系统库靠 Python 脚本字符串篡改、`procmgr` 被替换成了内核里的私有 `0xfff*` 桩函数。

本文不迁就现有临时实现，从第一性原理提出 **用户态 Mirch（User-Mode Mirch）** 的重新设计，面向跨内核通用机制，并以 Redox 微内核、`relibc-rs` 系统库、原生 Rust 测试套件（`ACID`、`RedoxFS`）与上游 C 测试套件（`relibc/tests`、`Sortix os-test`）为完整落地方案。

| 对比维度 | 当前实现 | 重新设计（User-Mode Mirch） |
| --- | --- | --- |
| 编译与链接边界 | 用户测试与改写后的 `relibc` 静态编入内核临时清单，受内核 `#![no_std]` 与宿主 `target_os` 约束，每换一例重编内核 | **多产物独立编译装载**：内核 1 份 MIR；每个用户守护进程与测试二进制按真实目标三元组 `x86_64-unknown-redox` 独立编译，按进程实例隔离全局静态区 |
| 用户内存与指针模型 | 栈、堆、TCB 在页表外的解释器私有内存；`transport.rs` 靠 `0x1700..0x2000`（2304 字节）拷贝，`thread_transport.rs` 用 64 槽伪造 futex | **页表支撑的统一用户虚拟内存**：堆（`dlmalloc`）、全局段、TLS/TCB 与取址栈变量全落在真实用户页表映射上；缺页与写时复制（CoW）走真实 `PageFault` 闭环，零传输槽拷贝 |
| `relibc-rs` 适配方式 | `prepare.py` / `threads.py` 对源码副本做字符串替换，抹除 `#[no_mangle]`，把部分进程全局改成 `#[thread_local]` | 零文本补丁，仅在 `relibc` / `generic-rt` / `redox-rt` 新增正式 `arch/kmiri` 模块替换 6 处汇编边界；保留 `#[no_mangle] extern "C"`、可变参数与真实 `dlmalloc`；数学库在 `kmiri` 下切换纯 Rust `libm` |
| Redox 系统服务 | 内核 `user.rs` 内置 `0xfffa..0xffff` 与 `CHILDREN` 表模拟极小部分 `procmgr`，无法覆盖完整 `waitpid`/进程组/信号/`exec` | **运行上游真实 Rust 守护进程**：内核 `arch/kmiri` 瘦身为纯硬件陷入层，直接解释运行真实 `procmgr`、`redoxfs`/`ramfs`、`ipcd`、`ptyd`、`nulld`/`randd` |
| 启动与批量执行开销 | 每例单独冷启动两轮，单用例超时 900–3600 秒，并行会踩踏构建目录 | **启动一次、快照分叉百次**：内核与核心守护进程就绪后由 `kmiri-testd` 触发[宿主进程快照](proposals/snapshot.md#r-snapshot.design)，将全套微内核启动开销摊销为每批 1 次 |
| 测例接入与覆盖 | 手工翻译 C 到 `original.rs` 并在 5 处文件登记；不支持用户态 `std` | **双轨流水线**：原生 Rust 套件（`ACID`、`RedoxFS`、库单测）以 `-Zbuild-std=std` 零修改运行；C 套件经 `clang -E` + `c2rust` 自动生成多入口镜像并配符号/差分校验 |

## 整体架构与五大核心机制
r[userspace-redesign.architecture]

重新设计后，整个系统按“构建产物的目标隔离”、“运行时的统一虚拟地址空间”与“微内核服务拓扑”解耦为四层：

```mermaid
flowchart TD
    subgraph Build["独立编译层 (目标三元组隔离)"]
        KBuild["Redox 内核 MIR (纯硬件 arch/kmiri)"]
        DBuild["Redox Rust 守护进程 MIR (procmgr / redoxfs / ipcd / ptyd)"]
        RBuild["原生 Rust 测例 MIR (-Zbuild-std=std: ACID / RedoxFS / 单测)"]
        CBuild["C 测例多入口 MIR (clang -E + c2rust -> relibc / Sortix)"]
        Lib["relibc-rs + redox-rt (正式 arch/kmiri + libm, 保留 extern C)"]
        Lib --> DBuild
        Lib --> RBuild
        Lib --> CBuild
    end

    subgraph Runtime["KMiri 解释器运行时"]
        Loader["多产物 MIR 加载器 (按进程实例隔离静态区)"]
        Mem["页表支撑的统一用户内存 (user_walk + CoW 元数据分裂 + 对象记账)"]
        Flow["用户流控制面 (fork 帧快照 / 线程 / 信号栈 / setjmp / exec)"]
        Snap["宿主 fork 快照分叉引擎 (启动一次, 分叉跑百例)"]
    end

    subgraph Guest["客体微内核执行视图"]
        Kernel["Redox 微内核 (上下文 / RMM 页表 / scheme IPC / futex / IRQ)"]
        Daemons["用户态核心服务 (procmgr / redoxfs / ipcd / ptyd / kmiri-testd)"]
        Case["目标被测进程 (真实 ELF 装载 + argv/envp/auxv + 完整 exit 链)"]
        Kernel <--> Daemons
        Daemons <--> Case
        Kernel <--> Case
    end

    KBuild --> Loader
    DBuild --> Loader
    RBuild --> Loader
    CBuild --> Loader
    Loader --> Mem
    Mem --> Flow
    Flow --> Snap
    Snap --> Guest
```

### 多产物 MIR 独立装载与真实 ELF 入口绑定
r[userspace-redesign.architecture.artifacts]

不再把用户代码编进内核的 Cargo 依赖图，而是让 KMiri 原生支持**一主多从的多产物 MIR 装载模型**：

1. **按真实目标三元组分别编译**：内核继续按内核目标编译；每个用户可执行文件（`bootstrap`、`procmgr`、`redoxfs`、`ipcd`、`ptyd`、`kmiri-testd` 及各测试套件）均以目标 `x86_64-unknown-redox`（或 `aarch64-unknown-redox`）独立编译为包含完整 MIR、静态初始数据与符号表的用户产物包，同时在 `initfs`/`RedoxFS` 中放置同名的真实 ELF（含正确 `PT_LOAD` 与唯一 `e_entry` 或 `NT_GNU_BUILD_ID` 标识）。
2. **原生保留 `target_os = "redox"` 与 C ABI 导出**：用户产物脱离内核 crate 图后，`relibc-rs` 无需移除 `#[unsafe(no_mangle)]`、`#[global_allocator]`、`#![feature(c_variadic)]` 或 panic 处理器。Rust 标准库、`libc` crate 与转译后的 C 代码直接按标准 C 符号链接到 `relibc-rs` 的原始函数体。
3. **按进程实例隔离静态数据区**：解释器为每个启动的用户进程分配独立的 `UserProcessInstance`，将其 `.rodata`/`.data`/`.bss` 映射到该进程用户页表对应的真实虚拟地址段。同一份 MIR 产物可被同时实例化为多个互不干扰的进程（如多客户端、多次 `exec` 或递归子进程），绝不与内核静态变量产生跨域访问。
4. **复用真实 ELF 解析与入口切换**：当内核或 `redox-rt::proc::fexec_impl` 打开磁盘上的 ELF 文件、映射 `PT_LOAD` 段并在用户栈顶排布 `[argc, argv..., NULL, envp..., NULL, auxv...]` 后，将上下文 `pc` 设为 ELF 入口并进入 `kern_miri_user_step`。KMiri 按入口标识（类似[用户程序提案](proposals/user-programs.md#r-uprog.design)中对 `execve` 入口的区分，升级为按映像 `build_id` 或绑定句柄精准匹配）绑定到对应用户 MIR 产物的 `_start(sp)`，在完全真实的初始用户栈上执行原版 `relibc_start`。

### 页表支撑的统一用户虚拟内存
r[userspace-redesign.architecture.memory]

将内核侧已验证的[三层内存记账](core-design/kernel-interface-semantics.md#r-ifs.memory.layers)对称扩展到用户空间，彻底消除“页表外私有堆”与“用户虚拟页”之间的割裂：

1. **所有可取址用户内存均驻留真实用户页表**：
   - ELF 静态段（`.data`/`.bss`/`.rodata`）、`mmap` 匿名与文件映射区、`brk` 堆区、`dlmalloc-rs` 分配的堆对象、线程栈上的取址局部变量，以及 `Tcb`/TLS 块，**全部位于当前进程页表所映射的用户虚拟地址上**，底层对应真实的伪物理页帧。
   - 纯标量、从未取址且不跨越系统调用边界的 MIR 局部临时槽仍留在解释器快速帧槽内，以兼顾解释性能。
2. **用户态分配器对象记账**：
   - `relibc-rs` 的 `dlmalloc-rs` 原样运行，通过真实的 `SYS_MMAP` 从内核申请匿名页，再自行切分堆块；
   - 仅在 `malloc`/`free`/`realloc` 边界调用轻量的用户态记账原语 `kern_miri_u_obj_born`、`kern_miri_u_obj_died`、`kern_miri_u_obj_realloc`，在真实用户虚拟地址上建立精确的 Miri 对象边界、初始化掩码与 Tree Borrows 借用树，从而在用户程序和 `relibc` 内部照常捕获越界、释放后使用（UAF）、二次释放与对齐 UB。
3. **直通指针访问与真实缺页/写时复制闭环**：
   - 用户流执行内存读写或原子指令时，KMiri 按当前 CPU 页表执行用户态权限检查（`PRESENT | USER | WRITABLE`，见[页表特性](core-design/kernel-page-tables.md#r-kernel-page-tables.features)）。
   - 遇到未映射页（按需分配、`mmap` 懒映射、栈自动扩展）或只读共享页的写操作（`fork` 后的写时复制 CoW），KMiri 不报内存错误，而是将用户流精确暂停在该 MIR 语句执行前，从 `kern_miri_user_step` 返回 `UserEntry::PageFault`。
   - 内核执行原生的 RMM 缺页与 CoW 拆页逻辑：为写操作分配新物理帧、拷贝旧帧并更新页表项。内核拷贝物理页时，KMiri 同步克隆该页内的初始化掩码、指针来源与 Tree Borrows 树到新物理帧，并将父子进程私有对象的分配身份解耦；若该映射属于 `MAP_SHARED`，父子页表持续指向同一物理帧，天然共享字节与数据竞争向量时钟（`VClock`）。
4. **系统调用零搬运与非法地址自然触发 `EFAULT`**：
   - `relibc-rs` 直接把用户对象的虚拟地址传给 `kern_miri_u_syscall`，内核通过[可缺页整块拷贝与原子原语](core-design/kernel-interface-semantics.md#r-ifs.bulk)安全读写用户页。
   - `SYS_FUTEX` 直接接收真实 `AtomicU32` 的用户虚拟地址，彻底淘汰 `0x1700` 传输槽与 64 槽 futex 代理；`readv`/`writev`、`redox-scheme` 共享队列与跨进程共享锁全部自然工作。
   - 对于 `acid/efault` 这类刻意传入 `0xdeadbeef` 的裸系统调用测试，用户侧直接传递整数地址而不构造 Rust 切片；进入内核 `kern_miri_copy` 后由页表检查自然返回缺页并由内核产生 `-EFAULT`。

### 进程、线程、信号、`exec` 与非局部跳转原语
r[userspace-redesign.architecture.lifecycle]

用户态与内核/守护进程的控制流交接全部收敛到极少数正交原语，不绕过任何 `relibc` 或 `redox-rt` 协议代码：

```mermaid
sequenceDiagram
    participant Test as "用户测试 / relibc-rs"
    participant Arch as "relibc arch/kmiri"
    participant KMiri as "KMiri 解释器"
    participant Kernel as "Redox 内核"
    participant Proc as "procmgr 守护进程"

    Test->>Arch: "调用 fork() -> 执行 prepare 回调与 CLONE_LOCK"
    Arch->>KMiri: "kern_miri_u_fork_prepare() 记录恢复点"
    Arch->>Kernel: "原生 redox-rt 向 procmgr 发起复制请求"
    Kernel->>Proc: "转发 scheme 请求 (复制地址空间与文件表)"
    Proc->>Kernel: "建立子上下文 (CoW 页表 + 相同 pc/sp)"
    Kernel->>KMiri: "调度子上下文进入 kern_miri_user_step"
    KMiri->>KMiri: "克隆调用线程 MIR 帧栈并关联新进程实例"
    KMiri-->>Arch: "父返回子 PID, 子返回 0 (同一调用点恢复)"
    Arch-->>Test: "各自执行 parent / child 回调并返回"
```

五类关键生命周期机制的精确语义如下：

1. **线程创建（`pthread_create`）**：`relibc` 按原生路径通过 `mmap` 分配线程栈与 `Tcb` 页、通过 `procmgr` 建立新内核线程上下文，仅在最后替换汇编跳板的位置调用 `kern_miri_u_thread_spawn(entry, arg, stack_sp, tls_base)`。内核调度该上下文时，KMiri 在同一 `UserProcessInstance` 内创建新用户流，共享进程静态区与页表地址空间，并设置该线程的独立 TLS 基址。
2. **进程复制（`fork`）**：保留 `relibc` 完整的进程级 `pthread_atfork` 回调表（`prepare` 逆序、父端 `parent` 正序、子端 `child` 正序，创建失败时父端回滚并补调 `parent` 回调且保留 `errno`）以及 `redox-rt` 与 `procmgr` 的全套消息交互。在架构层交接点由 `kern_miri_u_fork_prepare` 标记可快照暂停点；子上下文首次恢复时，KMiri 复制调用单线程的 MIR 调用栈帧（沿用并加固现有的[栈帧快照机制](core-design/kernel-userspace.md#r-kernel-userspace.snapshot)），页内堆、栈与静态对象则完全交给内核 CoW 页表按页懒分裂，不再需要一次性扫描复制整个私有堆。
3. **映像替换（`execve` / `fexec`）**：`redox-rt::proc::fexec_impl` 完成新 ELF 读取、新地址空间与 Grant 装载、`O_CLOEXEC` 描述符清理及栈参数铺设后，经 `kern_miri_u_exec_bind` 通知解释器切换目标产物。KMiri 清理旧进程实例的全部用户流与旧静态区元数据，在新地址空间上以目标 MIR 产物的 `_start(sp)` 重新启动。
4. **信号投递、备用栈与返回（`sigaction` / `sigaltstack` / `sigreturn`）**：内核按 Redox 原生信号机制把被中断的寄存器上下文写入用户态 `Sigcontrol`/`SigStack`（支持切换至 `sigaltstack` 指定的备用栈页），将上下文 `pc` 改为 `relibc` 注册的 `__relibc_internal_sigentry`。KMiri 识别信号入口地址后，在该上下文原有的暂停流之上压入一层信号处理流，解释执行 `redox-rt::signal` 的完整 Rust 分派器与用户信号处理函数；处理完毕调用 `kern_miri_u_sigreturn` 弹出该层信号流，由内核恢复原 `pc`/`sp`，若配置了 `SA_RESTART` 则按原协议回退 `pc` 自动重启被中断的系统调用。
5. **非局部跳转（`setjmp` / `longjmp` / `sigsetjmp` / `siglongjmp`）**：新增 `kern_miri_u_setjmp(env) -> i32` 与 `kern_miri_u_longjmp(env, val) -> !`。`setjmp` 在用户内存 `jmp_buf` 中写入 `(flow_id, generation, frame_depth, frame_token)`（`sigsetjmp` 额外按原生逻辑保存信号屏蔽字）；`longjmp` 校验目标帧仍存在于当前用户流的活跃调用栈上——若目标函数已经返回则立即报出精确的未定义行为诊断，否则逐层弹出中间 MIR 帧并正常解除它们的 Tree Borrows 帧保护器（不运行 Rust `Drop`，严格遵循 C `longjmp` 规范），将非零 `val`（传入 `0` 时按标准改写为 `1`）写回原 `setjmp` 的返回位置并继续执行。

### 真实微内核服务拓扑与快照分叉执行模型
r[userspace-redesign.architecture.services]

不再在内核里伪造服务，而是定义两档标准运行 Profile，并结合 KMiri 已实现的[宿主进程快照](proposals/snapshot.md#r-snapshot.design)解决微内核多守护进程的启动耗时问题：

1. **`kernel-min`（裸内核极速档）**：仅装载 Redox 内核与目标测试二进制，用于内核裸系统调用 ABI（如 `acid/efault`）、页表、TLB、futex 与 SMP 微基准测试，数秒内完成。
2. **`redox-std`（完整微内核服务档）**：启动 Redox 内核 → `bootstrap` → 真实上游 Rust 守护进程 **`procmgr`**、**`redoxfs`/`ramfs`**、**`ipcd`**、**`ptyd`**、**`nulld`/`zerod`/`randd`** → 启动轻量客体测试守护进程 **`kmiri-testd`**。
3. **启动一次、分叉百次**：当全部核心 scheme 注册就绪后，`kmiri-testd` 调用 `kern_miri_u_next_case(buf, cap)`。母本进程在此同步点执行宿主机 `fork` 快照；随后按批次分叉出 N 个独立子分支，每个分支在同一个已就绪微内核实例上瞬间拿到各自的测试载荷（`case_id`、`argv`、`envp`、`stdin`、文件夹具描述），为用例建立隔离工作目录，以 `fork + exec` 连续运行两轮被测程序，核对退出码、标准输出、文件系统副作用以及页帧数/文件句柄数/进程表项回收基线后关机。

这种拓扑同时带来两个核心收益：

- **消除虚假测试替身**：`procmgr`、`redoxfs`、`ipcd`、`ptyd` 本身就是 Redox 最关键的 Rust 系统组件，把它们纳入同一解释执行过程后，KMiri 会顺带检查这些守护进程内部的内存安全与跨进程并发 UB；
- **摊销启动与编译成本**：整套微内核与多守护进程只需冷启动一次，300+ 个测例以快照分叉执行，单测例实际耗时回归到测例自身逻辑量级。

### 双轨测例接入流水线与差分等价性校验
r[userspace-redesign.architecture.pipeline]

测例侧彻底废弃“每例手写一份 `original.rs` 并改五处配置”的模式，改为统一声明式清单驱动的双轨自动化流水线：

1. **轨道 A：原生 Rust 测例零修改运行（实现阶段 4 与阶段 5）**
   - 依托 `x86_64-unknown-redox` 独立产物构建与保留 C 符号的 `relibc-rs`，通过 `-Zbuild-std=std,core,alloc,panic_abort` 直接编译标准库 `std` 的 Redox 后端。
   - 上游 `ACID`（49 项测试 + 10 项基准）、`RedoxFS` 依赖挂载的 7 项集成测试以及 `relibc` 库内 64 项 Rust `#[test]` 均**不改上游测试主体源码**，直接编译为用户 MIR 产物，由 `kmiri-testd` 通过命令行参数选择具体测试名执行。
2. **轨道 B：上游 C 测例自动化转译与多入口打包（`kmiri-c2mir`）**
   - 面向 `relibc/tests`（316 项）与 `Sortix os-test`（2,171 项）：
     1. 使用 `clang --target=x86_64-unknown-redox -nostdinc -isystem relibc/include -E` 预处理，按 Redox 真实类型布局原样展开 `test_helpers.h` 中的 `ERROR_IF`/`UNEXP_IF` 宏与条件编译；
     2. 使用 `c2rust transpile` 生成保留完整指针运算、`#[repr(C)]` 布局、控制流与可变参数调用的 Rust 模块，仅机械改写入口符号为 `case_<id>_main(argc, argv, envp) -> c_int`；
     3. 按子系统把数十至数百个 C 用例聚合打包进若干 **多入口测试镜像（Multicall Suite Binary）**（如 `relibc-suite-core`、`relibc-suite-posix`、`relibc-suite-stdio`、`relibc-suite-signal`），共享一次 `relibc-rs` 编译与装载；
     4. **静态符号覆盖 + 差分等价校验**：构建阶段静态解析 C AST 调用的所有外部 libc 符号，确认全部解析至 `relibc-rs` 真实导出而非桩函数；运行阶段自动比对退出状态与 `tests/expected/*.stdout`，并支持对抽样或关键用例对照原生 QEMU Redox 运行录制的系统调用序列做自动差分核验。

## 分阶段实施路线图
r[userspace-redesign.roadmap]

按“先解耦编译与内存底座，再接入真实微内核服务与快照，最后全量放大测例吞吐”的顺序分七个阶段实施：

| 阶段 | 主题 | 前置依赖 | 核心交付 | 解锁的测例范围 | 验收红线 |
| --- | --- | --- | --- | --- | --- |
| **Phase 0** | 测例清单与分母治理 | 无 | 声明式 `manifest.toml`、自动从 `Makefile.kmiri.mk` / `ACID` / `Sortix` 同步脚本、显式标注 `not-applicable` 类别、定义快照分支派发协议 | 盘清 `relibc` 316 + `ACID` 49 + `Sortix` 2,171 + `RedoxFS` 53 全量账本 | 增删测例零手工改五处配置；结构化 `result.json` 覆盖通过/失败/跳过/不适用四态 |
| **Phase 1** | 多产物 MIR 装载与目标三元组解耦 | Phase 0 | KMiri 多产物加载器与按进程隔离的静态区；内核彻底移除 `cfg(kmiri_program)` 静态链接；用户产物按 `x86_64-unknown-redox` 独立构建 | 将现有 11 个运行器 ID 迁移至独立用户 MIR 产物 | 修改测例不再触发内核重编；`#[no_mangle] extern "C"` 与 `c_variadic` 在用户产物中原样可用 |
| **Phase 2** | 页表支撑的统一用户内存与 `relibc` `arch/kmiri` | Phase 1 | `user_walk` 缺页暂停与 CoW 元数据克隆、用户态 `dlmalloc` 对象记账原语；删除 `prepare.py`/`transport.rs`；接入纯 Rust `libm` | `relibc` 纯库、内存分配、数学、宽字符、格式化与 `stdio` 等约 150+ 项，以及 64 项库内 Rust 单测 | 零 `0x1700` 传输槽、零 64 槽 futex 代理、零源码字符串替换；定向负例（用户 UAF、越界、CoW 隔离、裸地址 `EFAULT`）全部精准触发 |
| **Phase 3** | 接入真实 Redox 守护进程与启动后快照 | Phase 2 | 编译并在线运行真实 `procmgr`、`redoxfs`/`ramfs`、`nulld`/`randd`；删除内核 `0xfffa..0xffff` 与 `CHILDREN`；启用 `kmiri-testd` 宿主快照 | 进程 `fork`/`exec`/`waitpid` 全集、进程级 `pthread_atfork`、线程同步 17 项、文件目录 34 项 | `procmgr` 与 `redoxfs` 原码运行无假桩；快照分叉分支与冷启动结果完全一致；两轮后页帧、句柄与进程表归零 |
| **Phase 4** | 信号投递、`sigaltstack` 与 `setjmp`/`longjmp` | Phase 3 | 嵌套信号流压栈与 `kern_miri_u_sigreturn`、`kern_miri_u_setjmp`/`longjmp` 帧回退与悬空帧 UB 检查 | `relibc` 信号与非局部跳转组 61 项 | 覆盖 `SA_RESTART`、`SA_SIGINFO`、`sigaltstack`、`killpg`、`WIFSIGNALED` 及 `longjmp` 返回已退出帧的 UB 诊断 |
| **Phase 5** | 事件、终端、IPC 服务与 `kmiri-c2mir` 全量覆盖 | Phase 4 | 在线接入 `ipcd`、`ptyd` 与内核 `event:`；全量编译运行 `c2mir` 多入口套件 | `relibc` 网络/事件/终端 27 项收官（可适用项覆盖率 >95%），并批量推进 `Sortix os-test` | `poll`/`select`/`epoll`、Unix 域套接字（含 `SCM_RIGHTS`）、`forkpty` 通过两轮资源回收检查 |
| **Phase 6** | Rust `std` 与上游 Rust 测试零修改（阶段 4 & 5） | Phase 3–5 | 打通 `-Zbuild-std=std` 的 `x86_64-unknown-redox` 用户产物构建；零修改编译运行上游 `ACID` 与 `RedoxFS` 挂载测试 | `ACID` 49 项中全部非内联汇编项、`RedoxFS` 7 项 `with_mounted` 集成测试 | 上游测试源码字节级零修改验证，完整归档覆盖率与新暴露 UB |

## 四层改造任务清单
r[userspace-redesign.tasks]

以下将各阶段工作拆解为面向 **`kmiri`、`redox`、`relibc-rs`、`Rust 测例`** 四个仓库/模块的工程改造清单，明确每一层的删除项、新增项、接口签名与验证标准。

### `kmiri`：解释器与机器模型怎么改
r[userspace-redesign.tasks.kmiri]

1. **多产物 MIR 加载与进程实例隔离（`src/shims/kmiri_user_flow.rs`、`src/mirch/config_toml.rs`）**
   - 在机器描述中新增 `[[user.binary]]` 配置段，字段包含 `name`、`mir_artifact`、`elf_path`、`entry_vaddr`（或 `build_id`）。
   - 引入 `UserProcessInstance` 结构，按进程维护独立的 `artifact_id`、静态段映射表（`DefId -> UserVAddr`）、用户堆对象账本、TLS 基址与活跃用户流列表，彻底切断与内核全局静态区的共享。
   - 当内核在 `kern_miri_user_step` 中切换到新的映像入口时，依据映像标识自动解析对应用户产物的 `_start` 函数指针并创建初始用户流。
2. **页表支撑的统一用户虚拟内存与 CoW 元数据分裂（`src/mirch/page_table.rs`、`src/alloc_addresses/`、`src/shims/kmiri_user_flow/`）**
   - 在解释器统一访存路径中识别当前是否处于用户流上下文：访问用户虚拟地址时走 `user_walk` 检查 `PRESENT | USER | WRITABLE`；权限不足或未映射时不报普通悬空错误，而是挂起当前 MIR 语句并返回 `UserEntry::PageFault { addr, access }`，待内核处理完缺页/CoW 恢复执行流后原地重试该语句。
   - 新增用户态对象生命周期记账（对齐内核侧 `object_born`/`object_died`/`object_realloc`），在用户页表对应的伪物理页上记录每个堆对象的边界、初始化掩码与 Tree Borrows 借用树。
   - 在物理页 CoW 拷贝路径（如内核通过带源/目的帧语义的拷贝原语拆分只读共享用户页）中，同步克隆旧页上的初始化掩码、指针来源与 Tree Borrows 树到新帧，并为子进程对象赋予独立分配身份；`MAP_SHARED` 页继续共享物理帧与 `VClock`。
3. **精简正交的用户态原语集合（`src/shims/foreign_items.rs`）**
   在解释器端提供统一的用户态 Mirch 原语签名，替代零散的临时桥接：

   ```rust,ignore
   unsafe extern "Rust" {
       // 系统调用与线程指针寄存器
       fn kern_miri_u_syscall(nr: usize, a0: usize, a1: usize, a2: usize, a3: usize, a4: usize, a5: usize) -> usize;
       fn kern_miri_u_tls_get() -> *mut u8;
       fn kern_miri_u_tls_set(ptr: *mut u8);

       // 用户分配器对象记账（落在真实用户页表地址上）
       fn kern_miri_u_obj_born(vaddr: usize, size: usize, align: usize) -> *mut u8;
       fn kern_miri_u_obj_died(ptr: *mut u8, size: usize, align: usize) -> *mut u8;
       fn kern_miri_u_obj_realloc_begin(ptr: *mut u8) -> *mut u8;
       fn kern_miri_u_obj_realloc_end(old: *mut u8, new: *mut u8, size: usize, align: usize) -> *mut u8;

       // 进程、线程与映像交接
       fn kern_miri_u_fork_prepare() -> u64;
       fn kern_miri_u_thread_spawn(
           entry: extern "C" fn(*mut u8) -> !,
           arg: *mut u8,
           stack_sp: usize,
           tls: usize,
       ) -> usize;
       fn kern_miri_u_exec_bind(image_id: usize, entry_pc: usize);

       // 信号恢复与非局部跳转
       fn kern_miri_u_sigreturn() -> !;
       fn kern_miri_u_setjmp(env: *mut u8) -> i32;
       fn kern_miri_u_longjmp(env: *const u8, val: i32) -> !;

       // 快照分支测例派发
       fn kern_miri_u_next_case(buf: *mut u8, cap: usize) -> usize;
   }
   ```

4. **信号栈压入与 `setjmp`/`longjmp` 帧回退**
   - 复用 `UserFlows::contexts` 的每上下文流栈结构，在内核把 `pc` 重定向至注册的信号入口函数时自动压入新流，在 `kern_miri_u_sigreturn` 时弹出并恢复底层被中断流。
   - 在 `src/shims/kmiri_user_flow/` 实现 `setjmp`/`longjmp` 栈帧令牌表，支持校验已返回帧（触发确定性 UB 诊断）与跨层弹出帧时正确释放 Tree Borrows 保护器。
5. **快照分支载荷注入与旧特判清理**
   - 将 `kern_miri_u_next_case` 接入[宿主进程快照](proposals/snapshot.md#r-snapshot.design)调度器，使每个分叉分支读取不同的测例配置字节流。
   - 逐步废弃 `.kmiri_process` 链接段特判、旧的 `kern_miri_u_load/store/cas` 手工搬运接口，以及 `fork.rs` 中因私有堆导致的同步对象限制。
   - **定向验证**：在 `kmiri/tests/{pass,fail}/kmiri/` 新增多产物装载、用户缺页/CoW 元数据分裂、用户堆 UAF/越界、信号嵌套与 `SA_RESTART`、`longjmp` 正常跳转与悬空帧 UB 诊断等专项单测。

### `redox`：内核移植层与基础系统服务怎么改
r[userspace-redesign.tasks.redox]

1. **内核移植层回归纯硬件抽象（`Redox/src/startup/memory/kmiri/`、`rmm/`）**
   - **彻底删除测试业务代码**：移除 `user.rs` 中拦截 `0xfffa..0xffff` 的私有分支、`CHILDREN` 静态表、`wait_child`、`fork_task` 与 `start_thread` 引导桩，以及 `Redox/Cargo.toml`、`build.rs`、`kmiri.sh` 中启用 `cfg(kmiri_program)` 静态链接 `redox-console` 的构建逻辑。
   - **完善标准硬件陷入闭环**：
     - `user_step` 循环仅分派真实硬件事件：`SYSCALL` 全部直通原生 `syscall::handle`；`PAGE_FAULT` 直通原生 RMM 缺页与 CoW 处理（在 CoW 复制物理页帧时调用支持元数据克隆的整页拷贝路径）；`INTERRUPT` 直通定时器、IPI 与 VirtIO 中断处理及抢占调度。
     - 在上下文结构与切入/切出用户态路径中保存与恢复每线程的用户 TLS 基址寄存器（对应真机 `FSBASE`/`TPIDR_EL0`）。
     - 对接 Redox 原生信号投递路径，按真实协议向用户页写入 `Sigcontrol`/`SigStack` 并将上下文 `pc` 切换至用户注册的 `sighandler_function`，不额外引入 KMiri 专用信号捷径。
2. **接入上游真实 Rust 守护进程（`Redox/redox-os` 与 `base` 仓库）**
   - 将 `redox-os/base` 纳入固定提交的源码清单与导出脚本（与 `relibc`、`redoxfs` 同样受提交校验与离线构建约束）。
   - 面向 `x86_64-unknown-redox` 独立构建并打包以下核心守护进程到内存 `initfs`：
     - `bootstrap` 与 `procmgr`（负责全部进程/线程创建、PID/PGID/会话、`waitpid` 全选项、信号路由与权限检查、孤儿收养）；
     - `redoxfs` 与 `ramfs`（负责持久化测试卷与 `/tmp` 隔离工作目录）；
     - `ipcd`（负责 Unix 域套接字、`SCM_RIGHTS` 描述符传递与 `sys_shm`）；
     - `ptyd` 以及 `nulld`、`zerod`、`randd`、`logd` 等基础设备 scheme。
3. **提供两档标准化机器与启动镜像配置**
   - 在 `Redox/redox-os` 下维护 `kernel-min.toml` 与 `redox-std.toml` 两份机器描述，彻底消除按测例硬编码 `client_count()` 的做法。
   - **定向验证**：保持原有内核 25 项单测、双核 SMP、AArch64 启动与 VirtIO 块设备回归；新增 `redox-std` 冷启动至 `kmiri-testd` 就绪并完成一次最小进程 `fork + exec + waitpid` 闭环的验收测试。

### `relibc-rs`：系统库、`redox-rt` 与 Rust `std` 后端怎么改
r[userspace-redesign.tasks.relibc]

1. **删除全部构建期源码字符串补丁与传输代理**
   - 删除 `Redox/relibc/kmiri/prepare.py`、`threads.py`、`transport.rs`、`thread_transport.rs`、`runtime.rs`。构建 `relibc-rs` 不再复制改写源码树，不再抹除 `#[unsafe(no_mangle)]` 或篡改 `target_os`。
2. **新增正式的纯 Rust `arch/kmiri` 架构层（仅替换真实硬件汇编）**
   在 `src/arch/kmiri/`、`generic-rt/src/arch/kmiri/`、`redox-rt/src/arch/kmiri/` 下以 `--cfg kmiri_arch` 启用（同时保持 `target_os = "redox"`）：
   - **`syscall.rs`**：将 `syscall0..syscall6` 映射为 `kern_miri_u_syscall`，零缓冲区拷贝，直接传递真实用户指针；
   - **`tls.rs`**：将读取与设置线程指针的汇编替换为 `kern_miri_u_tls_get` / `kern_miri_u_tls_set`，100% 保留 `src/ld_so/tcb.rs` 中 `Tcb::new` 基于真实页映射创建 TCB 与静态/动态 TLS 块的逻辑；
   - **`start.rs`**：提供纯 Rust `_start(sp: usize) -> !`，直接将真实用户栈指针交给原生 `relibc_start(sp)`，自动贯通 `argc`/`argv`/`envp`/`auxv`、`.init_array` 构造函数、主程序调用，以及返回后的 `exit()` → `atexit` → `stdio` 全流刷新 → `_exit(status)`；
   - **`fork_clone.rs`**：仅替换 `redox-rt/src/arch/` 中的 `__relibc_internal_fork_wrapper` 与 `__relibc_internal_rlct_clone` 汇编跳板，对接 `kern_miri_u_fork_prepare` 与 `kern_miri_u_thread_spawn`，完整保留 `redox-rt/src/proc.rs` 与 `thread.rs` 同 `procmgr` 的协议交互；
   - **`signal.rs`**：用纯 Rust 实现 `__relibc_internal_sigentry`，读取用户栈上的 `SigStack` 并调用 `redox-rt::signal` 原生分派器，结尾调用 `kern_miri_u_sigreturn`；
   - **`setjmp.rs`**：`setjmp`、`longjmp`、`sigsetjmp`、`siglongjmp` 对接 `kern_miri_u_setjmp` / `kern_miri_u_longjmp`，并在 `sig*` 变体中调用原生 `sigprocmask` 保存恢复信号掩码。
3. **分配器对象记账与纯 Rust 数学后端**
   - 在 `dlmalloc-rs` 包装层的 `malloc`/`calloc`/`realloc`/`free` 边界，在 `cfg(kmiri_arch)` 下插入 `kern_miri_u_obj_born`/`died`/`realloc` 钩子。
   - 在 `Cargo.toml` / `build.rs` 中，启用 `kmiri_arch` 时跳过 C 语言 `openlibm` 编译，将 `src/header/math/` 绑定到纯 Rust `libm` crate，使全部浮点数学接口成为可解释的 MIR。
4. **修复 `relibc` 自身的已知缺陷并恢复进程级静态语义**
   - 修复 `src/header/pthread/mod.rs` 的 `pthread_atfork`：改为进程级锁保护的全局注册表；`fork` 时快照回调列表并释放锁，按 POSIX 顺序执行 `prepare`（逆序）、`parent`（正序）、`child`（正序），底层创建失败时补调 `parent` 清理并保持 `errno` 不变。
   - 保持 `RNG`、`RNG_SAMPLER`、`PROC_CONTROL_STRUCT`、`CLONE_LOCK`、`FILETABLE`、`CWD`、`UMASK`、`OS_TID_TO_PTHREAD`、`KEYS` 原生的进程级静态定义，不再错误降级为 `#[thread_local]`。
5. **验证用户态 Rust `std` 链接**
   - 使用 `cargo check` / `cargo build --target x86_64-unknown-redox -Zbuild-std=std,panic_abort` 验证最小 `std` 程序（`std::fs::write`/`read`、`std::thread::spawn`、`std::process::Command`）能够直接链接 `arch/kmiri` 版 `relibc-rs` 产出完整用户 MIR。

### `Rust 测例`：原生套件、C 转译流水线与运行器怎么改
r[userspace-redesign.tasks.tests]

1. **单一声明式测例总表（`Redox/redox-os/tests/manifest.toml`）**
   - 编写同步工具自动从 `relibc/tests/Makefile.kmiri.mk`、`ACID` 注册表与 `Sortix os-test/misc/suites.list` 提取全部上游 ID，淘汰分散在 `kmiri.sh`、`console.rs` 与 `kmiri-case.py` 中的五处手工登记表。
   - 每条记录声明：`id`、`suite`、`source`、`track`（`rust-native` / `c-transpiled` / `raw-abi` / `not-applicable`）、`profile`（`kernel-min` / `redox-std`）、`fixtures`（初始文件/目录/权限/符号链接、`argv`、`envp`、`stdin`、`zoneinfo`、`/etc/hosts`）、`oracle`（期望退出码、`expected/*.stdout` 路径、后置断言与资源泄漏检查开关）以及 `na_reason`（不适用时的明确理由）。
2. **自动化 C→Rust 转译与多入口打包器（`tool/kmiri-c2mir/`）**
   - 输入 `manifest.toml` 中 `track = "c-transpiled"` 的 C 源码列表：
     - 调用 `clang --target=x86_64-unknown-redox -nostdinc -isystem relibc/include -E` 预处理并保留完整宏展开断言；
     - 调用 `c2rust transpile` 生成独立模块，自动将 `main` 重命名为唯一函数，并按组聚合成若干多入口测试镜像（`relibc-suite-*`、`sortix-suite-*`），通过标准 `extern "C"` 直连 `relibc-rs`；
     - 自动生成 **AST 符号清单**：提取每个 C 用例实际引用的 libc 外部符号，交由运行器核实所有目标库入口均在 `relibc-rs` 中实际命中，杜绝回退到桩函数。
3. **原生 Rust 套件零修改接入（`ACID`、`RedoxFS`、`relibc` 内部单测）**
   - 上游 `ACID` 直接作为独立用户 MIR 产物编译，通过 `argv` 传入测试名运行 49 项注册测试中的全部非内联汇编项；仅将依赖硬件专用指令的少数项（如 `avx2`、`direction_flag_int`、`rtsig_avx_preservation`）在 `manifest.toml` 中标注 `not-applicable (inline-asm)`。
   - 在 `redox-std` 环境下直接运行 `RedoxFS` 的 7 项 `with_mounted` 集成测试，验证真实挂载与文件映射行为。
   - 为 `relibc` 库内 64 项 `#[test]` 生成测试入口镜像，纳入独立分类统计并定期随 `relibc-rs` 改动定向复测。
4. **客体快照运行器（`kmiri-testd`）与宿主编排器（重构 `kmiri-case.py`）**
   - `kmiri-testd` 在快照分叉后按分支载荷创建独立工作目录、布置文件与环境变量、绑定 `stdin`/`stdout`/`stderr`、`fork + exec` 被测二进制连跑两轮，并在两轮结束后比对内核页帧、文件表与 `procmgr` 进程表计数是否回到基线。
   - 宿主 `kmiri-case.py` 统一支持三种模式：单项冷启动调试、单项附着快照复现、按组/全量快照分叉批跑；每项独立输出 `result.json` 与 `console.log`，并提供脚本自动同步更新本书的逐例覆盖表，避免手工维护账本失真。

## 关键权衡、边界与不适用范围
r[userspace-redesign.tradeoffs]

1. **真实微内核服务 vs 引导桩的耗时权衡**
   - 冷启动 `procmgr` + `redoxfs` + `ipcd` + `ptyd` 的单次开销确实高于裸内核脚本，但通过“多入口合并编译（免除每例重编内核）”与“就绪后宿主 `fork` 快照（免除每例重复冷启动）”，批量运行数百个测例的总耗时与单测例均摊成本反而远低于当前架构，同时额外收获了守护进程自身的 UB 检测能力。
2. **统一用户页表内存 vs 帧局部快速槽的性能权衡**
   - 并非把 MIR 的每个临时寄存器变量都塞进页表模拟：只有全局段、堆对象、TLS/TCB、显式 `mmap` 页以及被取址的栈局部变量才落在用户虚拟页上走 `user_walk`，其余标量局部变量保持在 Miri 原生帧局部槽中，从而在不牺牲语义完整性的前提下控制解释开销。
3. **不纳入 MIR 解释目标的明确边界**
   - 原生机器码动态链接器 `ld_so` / `dlopen` 对外部 `.so` 机器码的重定位与执行；
   - CPU 专用指令集与标志位汇编测试（如 `ACID` 的 `avx2`、`direction_flag_int`、`rtsig_avx_preservation`）；
   - C++ 运行时与异常展开 ABI（`*.cpp` 测试）；
   - 把解释器虚拟时间当作原生性能吞吐基准（如 `ACID` 的 10 个 `benches` 仅作功能与内存安全压力验证，不作性能结论）。

上述四类项目在 `manifest.toml` 与本书统计中均明确标注为 `not-applicable` 或独立标注验证口径，确保所有覆盖率指标可追溯、可复核、无水分。
