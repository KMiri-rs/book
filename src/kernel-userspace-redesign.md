# 解释执行内核系统库与用户态测试的重新设计
r[userspace-redesign.overview]

KMiri 之所以能在不模拟完整硬件的前提下解释运行多个 Rust 内核，核心在于[核心设计](core-design.md#r-core.approach)确立的 **Mirch 伪 CPU 架构**：内核仅替换薄薄一层 `arch/kmiri`，其余页表管理、物理页帧分配器、调度器与协议栈原样编译，并通过“页表翻译 + 伪物理页帧 + Miri 对象记账”直接运行。

[现状评估](core-design/kernel-userspace-review.md#r-kernel-userspace-review.bottlenecks)表明，当前用户态与 `relibc` 适配之所以在覆盖面和可维护性上遇到天花板，根本原因是用户态偏离了 Mirch 原则：用户程序被当作 `#![no_std]` 库静态编进内核二进制、用户堆与栈落在页表之外的解释器私有内存、系统调用缓冲靠 `0x1700` 单页槽手工搬运、系统库靠 Python 脚本字符串篡改、`procmgr` 被替换成了内核里的私有 `0xfff*` 桩函数。

本文不迁就现有临时接法，从第一性原理提出 **用户态 Mirch（User-Mode Mirch）** 的重新设计，面向跨内核通用机制，并以 Redox 微内核、`relibc-rs` 系统库、原生 Rust 测试套件（`ACID`、`RedoxFS`）与上游 C 测试套件（`relibc/tests`、`Sortix os-test`）为完整落地方案。同时明确：**现有的 MIR 帧栈快照（`Frame::try_snapshot_stack`）、`kern_miri_user_step` 暂停与恢复机制、Tree Borrows 借用保护、局部变量延迟取址的竞争时钟修复，以及前期在 Redox 内核（私有 futex 按地址空间与虚拟地址做键、`UserScheme::kreadoff` 短读边界、scheme 断开唤醒）和 `relibc`/共享 `syscall` 库（`pthread` 布局检查、`pthread_join` 释放前结束借用、文件调用元数据对齐）中沉淀的修复，均作为迁移基线原样保留**，不在重构中丢弃。

| 对比维度 | 当前实现 | 重新设计（User-Mode Mirch） |
| --- | --- | --- |
| 编译与链接边界 | 用户测试与改写后的 `relibc` 静态编入内核临时清单，受内核 `#![no_std]` 与宿主 `target_os` 约束，每换一例重编内核 | **独立预编译 + 单 `TyCtxt` 多产物装载**：内核与各用户程序分别预编译为独立 `.rlib` 产物，经极薄合成根驱动装入同一 `MiriMachine`，按进程实例隔离静态区与外部符号，改用户程序不重编内核 |
| 用户内存与指针模型 | 栈、堆、TCB 在页表外的解释器私有内存；`transport.rs` 靠 `0x1700..0x2000`（2304 字节）搬运，`thread_transport.rs` 用 64 槽无回收表代理 futex | **三层分离的统一用户内存**：逻辑分配对象（归属进程地址空间）、进程 VMA 与底层物理页帧分开建模；堆（`dlmalloc`）、全局段、TLS/TCB 与取址栈变量均驻留用户页表，零传输槽拷贝 |
| `relibc-rs` 适配方式 | `prepare.py` / `threads.py` 对源码副本做字符串替换，抹除 `#[no_mangle]`，把部分进程全局改成 `#[thread_local]` | 零文本补丁，仅在 `relibc` / `generic-rt` / `redox-rt` 新增正式 `arch/kmiri` 模块替换 6 处汇编边界；保留 `#[no_mangle] extern "C"`、可变参数与真实 `dlmalloc`；数学库在 `kmiri` 下切换纯 Rust `libm` 并单独标记 |
| Redox 系统服务 | 内核 `user.rs` 内置 `0xfffa..0xffff` 与 `CHILDREN` 表模拟极小部分 `procmgr`，引导协议仅传非阻塞位且仅支持正 PID | **运行上游真实 Rust 守护进程**：内核 `arch/kmiri` 瘦身为纯硬件陷入层，直接解释运行真实 `procmgr`、`redoxfs`/`ramfs`、`ipcd`、`ptyd`、`nulld`/`randd`，保留 `redox-rt` 全部句柄协议 |
| 启动与批量执行开销 | 每例单独冷启动两轮，单用例超时 900–3600 秒，并行会踩踏构建目录 | **启动一次、快照分叉验证**：内核与核心守护进程就绪后由 `kmiri-testd` 触发[宿主进程快照](proposals/snapshot.md#r-snapshot.design)以摊销启动耗时，按代表用例实测分阶段耗时并与冷启动做一致性核对 |
| 测例接入与覆盖 | 手工翻译 C 到 `original.rs` 并在 5 处文件登记；不支持用户态 `std` | **双轨流水线 + 正交统计口径**：原生 Rust 套件（`ACID`、`RedoxFS`、库单测）以 `-Zbuild-std=std` 零修改运行；C 套件经 `clang -E` + `c2rust` 生成多入口镜像，分离静态符号检查与按输入的动态路径审计 |

## 整体架构与五大核心机制
r[userspace-redesign.architecture]

重新设计后，整个系统按“独立预编译与单 `TyCtxt` 多产物装载”、“三层分离的用户虚拟内存”、“正交控制流原语”与“真实微内核服务拓扑”解耦为四层：

```mermaid
flowchart TD
    subgraph Build["独立预编译层 (按产物边界解耦)"]
        KBuild["Redox 内核 .rlib (纯硬件 arch/kmiri)"]
        DBuild["Redox 守护进程 .rlib (procmgr / redoxfs / ipcd / ptyd)"]
        RBuild["原生 Rust 测例 .rlib (-Zbuild-std=std: ACID / RedoxFS / 单测)"]
        CBuild["C 测例多入口 .rlib (clang -E + c2rust -> relibc / Sortix)"]
        Lib["relibc-rs + redox-rt (正式 arch/kmiri + libm, 保留 extern C)"]
        Lib --> DBuild
        Lib --> RBuild
        Lib --> CBuild
    end

    subgraph Runtime["KMiri 解释器运行时 (单一 TyCtxt 竞技场)"]
        Driver["极薄合成根驱动 + 多产物注册表 (ImageId / LoadedInstance)"]
        Mem["三层用户内存模型 (LogicalObject / VMA / PhysicalFrame + 零副作用缺页)"]
        Flow["用户流控制面 (冻结 fork 快照 / 线程 / 信号栈 / setjmp / exec)"]
        Snap["宿主 fork 快照分叉引擎 (待实测验证摊销收益)"]
    end

    subgraph Guest["客体微内核执行视图"]
        Kernel["Redox 微内核 (上下文 / RMM 页表 / scheme IPC / futex / IRQ)"]
        Daemons["用户态核心服务 (procmgr / redoxfs / ipcd / ptyd / kmiri-testd)"]
        Case["目标被测进程 (真实 ELF 装载 + argv/envp/auxv + 完整 exit 链)"]
        Kernel <--> Daemons
        Daemons <--> Case
        Kernel <--> Case
    end

    KBuild --> Driver
    DBuild --> Driver
    RBuild --> Driver
    CBuild --> Driver
    Driver --> Mem
    Mem --> Flow
    Flow --> Snap
    Snap --> Guest
```

### 多产物 MIR 装载协议：单 `TyCtxt` 接口与映像/实例/地址空间分离
r[userspace-redesign.architecture.artifacts]

`MiriMachine<'tcx>` 当前只持有一个 `TyCtxt<'tcx>`：解释器中所有 `DefId`、单态化泛型 `Instance<'tcx>`、`TyAndLayout<'tcx>`、静态初始化器以及各线程挂起的 `Frame<'tcx>` 都锚定在该唯一 `'tcx` 竞技场内。若试图在运行中途切换或销毁 `TyCtxt`，内核与常驻守护进程仍存活的挂起调用帧就会失效。因此，设计必须先给出**编译产物与单一 `TyCtxt` 运行时之间最小可验证的接口**：

1. **独立预编译 + 极薄合成根驱动（不重编内核、不裂开 `TyCtxt`）**：
   - 内核与每个用户可执行体（`bootstrap`、`procmgr`、`redoxfs`、`ipcd`、`ptyd`、`kmiri-testd` 及各测试套件）各自独立编译为预构建的 `.rlib`（含完整 MIR 元数据）；同时在 `initfs`/`RedoxFS` 中放置同名的真实 ELF 文件（含 `PT_LOAD` 段与唯一的 `.note.gnu.build-id`）。
   - 每个用户产物导出一个编译期静态描述符 `KmiriImageDescriptor`，包含：`build_id`、入口函数 `_start`、静态初始化模板表以及本产物的外部 C 符号表（在产物边界用唯一前缀链接名如 `__kmiri_img_<id>_<sym>` 隔离不同产物的 `extern "C"` 导出，既在产物内部保留 `relibc-rs` 原生符号解析，又避免进入合成根驱动时发生跨产物重名冲突）。
   - 运行器生成一个极薄的合成根驱动 crate（仅含 `extern crate` 声明与描述符表注册），把预编译好的内核 `.rlib` 与用户产物 `.rlib` 一次性装入**同一个 `TyCtxt<'tcx>`**。由此，所有 `DefId`、泛型 `Instance<'tcx>`、类型布局、静态初始化器与源码 Span 均由同一个 `TyCtxt<'tcx>` 统一解析并在整个运行期存活；修改某个用户测例或守护进程时，只需重编该用户 `.rlib` 和这数十行合成根驱动，**不会触发内核或其他未改产物的重编译**。
2. **明确分离三层运行时身份**：
   入口虚拟地址 `e_entry` 在不同 ELF（尤其静态/PIE 程序）中完全可能相同，同一份映像也会被多个进程同时装载。因此运行时必须严格区分三层实体：
   - **映像身份（`ImageId`）**：由 ELF 的 `build_id`（或映像内容摘要）唯一标识，负责选择对应的 `KmiriImageDescriptor` 与用户 MIR 包，**不靠可能撞车的 `e_entry` 区分不同程序**；
   - **装载实例（`LoadedInstance`）**：一次 `spawn` 或 `exec` 将某个 `ImageId` 装入目标基址 `load_bias` 时建立的实例。解释器拦截对该产物内 `static` `DefId` 的求值，为每个 `LoadedInstance` 在目标地址空间的真实用户页上独立物化 `.rodata`/`.data`/`.bss`，并在物化与重定位时完成三项绑定：将静态数据中的内部数据指针重绑定到本实例的虚拟对象地址、将静态表中的函数指针绑定到本 `ImageId` 对应的 MIR `Instance<'tcx>`、将 TLS 模板偏移关联到每线程的 `tls_base + offset`；
   - **进程地址空间（`AddressSpaceId`）**：由内核页表根与 Redox 地址空间标识，管理该进程的虚拟区间映射与物理页帧。`fork` 复制出新的 `AddressSpaceId` 并克隆父进程的 `LoadedInstance` 状态；`exec` 则销毁旧 `LoadedInstance`，在进程内按新 `ImageId` 与新 `load_bias` 重建实例。
3. **复用真实 ELF 解析与最小原型验收**：
   - 内核或 `redox-rt::proc::fexec_impl` 打开磁盘上的 ELF，真正解析头信息、映射 `PT_LOAD` 并在用户栈顶排布 `[argc, argv..., NULL, envp..., NULL, auxv...]`；当内核将该上下文切换至入口进入 `kern_miri_user_step` 时，KMiri 根据 `ImageId` 与 `LoadedInstance` 绑定到该产物的 `_start(sp)` 执行原版 `relibc_start`。
   - **专项验收用例**：① 用**两个 `e_entry` 完全相同的不同 ELF 映像**在同一内核上交替与并发装载，确认各自落入正确的 MIR 产物；② 用**同一映像启动两个进程**，分别修改静态变量并执行一次**经静态数据表中函数指针发起的间接调用**，验证两进程静态区互不串扰且函数指针指向正确目标；③ 在两个用户程序中分别注入 UB，确认诊断堆栈精确指向各自源码文件与行号。

### 页表支撑的三层分离统一用户内存模型
r[userspace-redesign.architecture.memory]

把内核侧的[三层内存记账](core-design/kernel-interface-semantics.md#r-ifs.memory.layers)延伸到用户空间时，不能简单把对象元数据直接绑死在物理页帧上——否则一个跨两页的 8 KiB 对象在 `fork` 后若子进程只写第一页触发 CoW、第二页仍与父进程共用物理帧，对象的边界与跨页借用就会分裂，父进程随后释放该对象也会污染子进程的第二页。因此必须**把逻辑分配对象、进程虚拟地址区间（VMA）与底层物理页帧分开建模**：

1. **三层解耦建模与 8 KiB 跨页部分 CoW 语义**：
   - **逻辑分配对象层（归属进程 `AddressSpaceId` 的 `LogicalObject`）**：记录对象连续的虚拟起止区间 `[vaddr, vaddr + size)`、独立 `AllocId`、跨页连续的 Tree Borrows 借用树及私有访问历史。`relibc-rs` 的 `dlmalloc-rs` 通过真实 `SYS_MMAP` 获取用户页，在 `malloc`/`free`/`realloc` 边界调用 `kern_miri_u_obj_born`/`died`/`realloc` 登记或终结 `LogicalObject`（未取址的纯标量局部变量仍留在 Miri 帧局部槽以保持性能）。
     - **`AllocId` 与借用标签何时分离**：在 **`fork` 地址空间克隆提交点**，解释器立即为子进程所有私有 `LogicalObject` 派生全新的子进程 `AllocId`、克隆整棵跨页 Tree Borrows 树并重映射保护器标签（底层物理页帧字节仍保持只读共享、按需延迟复制）。因此对于一个**跨两页的 8 KiB 堆对象**，即便 `fork` 后子进程只改写第一页触发 CoW 换了新物理帧、第二页仍与父进程共用原物理帧，子进程看到的整个 8 KiB 对象自始至终保持**单一连续 `AllocId` 与完整跨页借用边界**，父子各自释放对象、借用保护与数据竞争历史完全互不污染。
   - **进程虚拟地址区间层（VMA）**：记录每段用户虚拟区间的共享属性（`Private` 或 `MAP_SHARED`）与生命周期。执行 `munmap` 解除映射时，立即使落在该区间内的私有 `LogicalObject` 失效；**即便随后在同一虚拟地址再次 `mmap` 出新页，通过旧指针读写该地址仍因 `AllocId` 已死而立即触发 UAF 诊断**。
   - **底层物理页帧层（`PhysicalFrame`）**：承载真实字节内容及共享页元数据。
     - 对于 **`MAP_SHARED` 区间**（包括同一进程内的双虚拟别名映射，以及跨进程共享页），初始化位图、指针来源与并发向量时钟 `VClock` 直接锚定在底层共享 `PhysicalFrame`（共享 backing 对象）上，使不同虚拟别名共享完整访问历史与原子同步关系；
     - 当**内核向用户页写入**（如 `kern_miri_copy` 读文件回填用户缓冲区或清零新页）时，按实际写入的物理字节区间将该页对应字节标记为已初始化、清除或更新相应指针来源（纯数据写入清除旧指针 provenance），并在系统调用返回时建立内核→用户的同步关系，避免误报未初始化或假竞争。
2. **缺页暂停的零副作用保证与跨页进度保存**：
   用户流访问用户内存时，KMiri 按当前 CPU 页表走 `user_walk` 检查 `PRESENT | USER | WRITABLE`（见[页表特性](core-design/kernel-page-tables.md#r-kernel-page-tables.features)）。为防止缺页后重放 MIR 语句造成副作用重复提交，按操作类别明确规定恢复语义：
   - **单位置标量读写与原子读改写（RMW / CAS）**：先对访问覆盖的全部字节（含跨页首尾两页）完成页表权限预检（读检 `PRESENT | USER`，写及原子 RMW/CAS 预检 `PRESENT | USER | WRITABLE`）。只要任一页缺页或需 CoW 拆页，就在修改目标内存、推进 Tree Borrows 状态、更新 `VClock` 或写回 MIR 返回目标 `Place` **之前**暂停并返回 `UserEntry::PageFault`，确保原子读改写恢复后**只提交一次**；
   - **跨页整块拷贝与填充（`copy_nonoverlapping`、`copy`、`write_bytes`、内核 `kern_miri_copy`）**：不允许在第二页缺页恢复后重放第一页已提交的写入。对此类多字节操作，在用户流 `Stop` 状态中记录**已提交字节偏移 `progress: usize`**（或先完成无并发副作用区间的权限预检），内核补页恢复后从 `offset = progress` 继续剩余字节；
   - **页表检查绝不掩盖对象错误**：`user_walk` 放行后立即执行逻辑对象存活、边界与借用检查，对已 `free` 但所在虚拟页仍处于有效映射中的空闲堆内存解引用必须照常报 UAF。
3. **系统调用零搬运与并排正反例验收**：
   - `relibc-rs` 直接把真实用户虚拟地址传给 `kern_miri_u_syscall`，彻底淘汰 `0x1700` 缓冲（迁移后用 **2305 字节的读和写** 分别验证已解除 2304 字节上限）与 64 槽无回收 futex 代理（用顺序创建销毁 65 个以上不同地址锁验证）。
   - **必过的并排正反验收组合**：① 可恢复的 CoW 写缺页与跨页拷贝第二页缺页；② 跨两页的 8 KiB 对象在 `fork` 后子进程仅写第一页、父进程释放原对象，子进程跨两页读写与借用连续有效；③ `MAP_SHARED` 双虚拟别名无同步读写报竞争、原子同步通过；④ 内核 `usercopy`（`kern_miri_copy`）遇到非法地址（如 `0xdeadbeef`）返回 `EFAULT`；⑤ 用户解引用已 `free` 但页仍映射的对象触发 UAF；⑥ `munmap` 后同址重映射并用旧指针访问触发 UAF。

### 进程、线程、信号、`exec` 与非局部跳转原语
r[userspace-redesign.architecture.lifecycle]

用户态控制流交接全部收敛到极少数正交原语，**绝不把 `redox-rt` 应受解释的 Rust 运行时逻辑挪进服务替身**。以 `fork` 为例，`procmgr` 只负责分配子进程与首线程句柄，而文件表复制、Grant CoW 地址空间构建、寄存器安装与子线程启动均由受 KMiri 解释执行的 `redox-rt::proc::fork_inner` 直接向内核操作能力句柄完成：

```mermaid
sequenceDiagram
    participant Test as "用户测试 / relibc"
    participant RT as "redox-rt (fork_inner)"
    participant Arch as "arch/kmiri"
    participant KMiri as "KMiri 解释器"
    participant Kernel as "Redox 内核"
    participant Proc as "procmgr 守护进程"

    Test->>RT: "fork() -> 进程级 prepare 回调与 CLONE_LOCK"
    RT->>Proc: "new_child_process: 申请子 proc_fd 与 thr_fd"
    Proc-->>RT: "返回子句柄与 pid"
    RT->>Kernel: "操作内核句柄复制 filetable-binary/copy"
    RT->>Kernel: "遍历 GrantDesc 建立并安装 CoW 新地址空间"
    RT->>Arch: "进入 __relibc_internal_fork_wrapper 交接点"
    Arch->>KMiri: "kern_miri_u_fork_prepare() 同步冻结不可变父栈快照"
    KMiri-->>Arch: "返回 snapshot_id (父继续, 失败可 fork_abort)"
    RT->>Kernel: "安装 current-filetable/refresh 与子上下文寄存器"
    RT->>Kernel: "向 new_thr_fd/start 写入启动子上下文"
    Kernel->>KMiri: "子首次获调度进入 kern_miri_user_step"
    KMiri->>KMiri: "消费 FrozenForkSnapshot 安装子进程首条用户流"
    KMiri-->>Test: "父返回子 PID, 子返回 0 -> 各自执行 parent/child 回调"
```

五类关键生命周期机制的精确语义如下：

1. **线程创建（`pthread_create`）**：`relibc` 按原生路径通过 `mmap` 分配线程栈与 `Tcb` 页、通过 `procmgr` 与内核句柄建立新线程上下文，仅在替换汇编跳板的位置调用 `kern_miri_u_thread_spawn(entry, arg, stack_sp, tls_base)`。内核调度该上下文时，KMiri 在同一 `LoadedInstance` 与 `AddressSpaceId` 内创建新用户流并绑定独立 TLS 基址。
2. **进程复制（`fork`）——明确冻结时点、安装与失败撤销**：
   - **冻结时点（Freeze）**：子上下文首次获调度时，父线程可能已从 `fork` 返回、改写局部变量甚至提前退出，因此绝不能推迟到子线程运行时才去读父栈。必须在 `fork_inner` 向 `new_thr_fd/start` 写入启动子线程**之前**的协议确定复制点，由 `kern_miri_u_fork_prepare` **同步冻结并保存一份不可变的 `FrozenForkSnapshot`**（包含调用线程此刻的 MIR 帧栈深拷贝、帧局部槽值、初始化掩码、私有 `LogicalObject` 的新 `AllocId` 与 Tree Borrows 保护器映射），返回 `snapshot_id`。
   - **安装（Install）与失败撤销（Abort）**：若 `fork_inner` 后续步骤失败，调用 `kern_miri_u_fork_abort(snapshot_id)`（或在句柄关闭时自动回收未消费快照）彻底撤销，随后由 `relibc` 执行 `parent` 清理回调并保留 `errno`；若成功，则当子上下文首次被调度进入 `kern_miri_user_step` 时消费该不可变快照安装子进程首条用户流，并以 `0` 返回原调用点。
   - **三种调度 + 两项负例验收**：强制覆盖 ① 父进程先运行完并退出后子进程才首次调度；② 子进程抢在父进程返回前运行至退出；③ 中途注入创建失败触发 `fork_abort` 与 `parent` 回调清理；同时保留子进程未初始化读取和违反 Tree Borrows 参数保护器写入两项既有负例。
3. **映像替换（`execve` / `fexec`）**：`redox-rt::proc::fexec_impl` 完成新 ELF 读取、新地址空间与 Grant 装载、`O_CLOEXEC` 描述符清理及用户栈参数铺设后，经 `kern_miri_u_exec_bind` 将新上下文绑定到目标 `ImageId` 与 `load_bias`。KMiri 清理旧进程实例的全部用户流与旧 `LoadedInstance`，在新的地址空间上从目标 MIR 产物的 `_start(sp)` 重新开始。
4. **信号投递、备用栈与返回（`sigaction` / `sigaltstack` / `sigreturn`）**：内核按 Redox 原生信号机制把被中断的寄存器上下文写入用户态 `Sigcontrol`/`SigStack`（支持切换至 `sigaltstack` 指定的备用栈页），将上下文 `pc` 改为 `relibc` 注册的 `__relibc_internal_sigentry`。KMiri 识别信号入口地址后，在该上下文原有的暂停流之上压入一层信号处理流，解释执行 `redox-rt::signal` 的完整 Rust 分派器与用户信号处理函数；处理完毕调用 `kern_miri_u_sigreturn` 弹出该层信号流，由内核恢复原 `pc`/`sp`，若配置了 `SA_RESTART` 则按原协议回退 `pc` 自动重启被中断的系统调用。
5. **非局部跳转（`setjmp` / `longjmp` / `sigsetjmp` / `siglongjmp`）**：新增 `kern_miri_u_setjmp(env) -> i32` 与 `kern_miri_u_longjmp(env, val) -> !`。`setjmp` 在用户内存 `jmp_buf` 中写入 `(flow_id, generation, frame_depth, frame_token)`（`sigsetjmp` 额外按原生逻辑保存信号屏蔽字）；`longjmp` 校验目标帧仍存在于当前用户流的活跃调用栈上——若目标函数已经返回则立即报出精确的未定义行为诊断，否则逐层弹出中间 MIR 帧并正常解除它们的 Tree Borrows 帧保护器（不运行 Rust `Drop`，严格遵循 C `longjmp` 规范），将非零 `val`（传入 `0` 时按标准改写为 `1`）写回原 `setjmp` 的返回位置并继续执行。

### 真实微内核服务拓扑与快照分叉执行模型
r[userspace-redesign.architecture.services]

不再在内核里伪造服务，而是定义两档标准运行 Profile，并结合 KMiri 已实现的[宿主进程快照](proposals/snapshot.md#r-snapshot.design)探索微内核多守护进程场景下的启动摊销：

1. **`kernel-min`（裸内核极速档）**：仅装载 Redox 内核与目标测试二进制，用于内核裸系统调用 ABI（如 `acid/efault`）、页表、TLB、futex 与 SMP 微基准测试。
2. **`redox-std`（完整微内核服务档）**：启动 Redox 内核 → `bootstrap` → 真实上游 Rust 守护进程 **`procmgr`**、**`redoxfs`/`ramfs`**、**`ipcd`**、**`ptyd`**、**`nulld`/`zerod`/`randd`** → 启动轻量客体测试守护进程 **`kmiri-testd`**。
3. **三时点相对增量资源检查**：常驻内核与守护进程自身持续持有物理页帧、文件句柄与进程表项，因此资源回收判据不能写成“计数归零”，也不能把裸引导路径下“两轮均为 277 帧”的历史数字当作新服务配置的绝对基线。`kmiri-testd` 必须在三个明确时点采样物理页帧数、文件表项、`procmgr` 进程/线程表项与等待队列：
   - **`T0`（核心守护进程就绪、派发测例前）**；
   - **`T1`（第一轮被测进程退出并完成服务侧清理后）**；
   - **`T2`（第二轮被测进程退出并完成服务侧清理后）**。
   验收要求被测 PID、临时文件句柄与等待者均已清理，**相对服务就绪基线的资源增量归零**（若第一轮存在一次性冷缓存初始化，至少满足 `T2 == T1` 且显式核对差值来源）。
4. **快照摊销收益作为待实测验证的目标**：
   - 宿主 `fork` 快照能够摊销内核与核心守护进程的冷启动开销，但单测例自身的 `fork`、CoW 拆页、MIR 解释执行与日志审计成本仍随用例复杂度变化，实际净收益需要实测确认。
   - **定量评估与等价校验方案**：选取 `unistd/write`（轻调用）、在线文件操作如 `unistd/ftruncate`（跨进程 IPC）与 `pthread/thread_fork`（多线程多进程高负载）三类代表用例，分别记录**构建、冷启动至 `T0`、宿主分叉恢复、用例主体与审计**四段耗时；并在相同随机种子下核对冷启动与快照分支的标准输出、退出状态、调用轨迹及 `T0`/`T1`/`T2` 资源变化完全一致。

### 双轨测例接入流水线与静态/动态分离审计
r[userspace-redesign.architecture.pipeline]

测例侧彻底废弃“每例手写一份 `original.rs` 并改五处配置”的模式，改为统一声明式清单驱动的双轨流水线，并严格保持统计口径正交、静态绑定与动态路径分离校验：

1. **正交记录元数据与等级口径**：
   `manifest.toml` 与每次运行产出的 `result.json` 必须分别独立记录以下字段，不把翻译手段与覆盖等级混为一谈：
   - `source_language`（`c` / `rust` / `cpp`）；
   - `translation`（`none` / `handwritten-rust` / `c2rust`）；
   - `actual_path`（`relibc` / `redox_syscall` / `std` 等实际命中的实现路径）；
   - `audit_level`（继续沿用[重写规则](appendix/redox-tests.md#r-redox.tests.levels)的 `L0`–`L3`、`raw-abi`、`pending`、`not-applicable` 按实际路径与上游判据评定）；
   - `backend_notes`（例如数学测试用纯 Rust `libm` 替代 `openlibm` 时显式记录 `math_backend = "rust-libm"`）；`not-applicable` 项保留在上游总分母中并附 `na_reason`。
2. **轨道 A：原生 Rust 测例零修改运行（实现阶段 4 与阶段 5）**：
   - 依托独立预编译与保留 C 符号的 `relibc-rs`，通过 `-Zbuild-std=std,core,alloc,panic_abort` 编译 `std` 的 Redox 后端。
   - 上游 `ACID`（49 项测试 + 10 项基准）、`RedoxFS` 依赖挂载的 7 项集成测试以及 `relibc` 库内 64 项 Rust `#[test]` 均**不改上游测试主体源码**，直接编译为用户产物，由 `kmiri-testd` 通过命令行参数选择具体测试名执行。
3. **轨道 B：上游 C 测例自动化转译与多入口打包（`kmiri-c2mir`）**：
   - 面向 `relibc/tests`（316 项）与 `Sortix os-test`（2,171 项）：
     1. 使用 `clang --target=x86_64-unknown-redox -nostdinc -isystem relibc/include -E` 预处理，按 Redox 真实类型布局展开 `test_helpers.h` 的 `ERROR_IF`/`UNEXP_IF` 宏与条件编译；
     2. 使用 `c2rust transpile` 生成保留完整指针运算、`#[repr(C)]` 布局、控制流与可变参数调用的 Rust 模块，仅机械改写入口符号为 `case_<id>_main(argc, argv, envp) -> c_int`；
     3. 按子系统聚合成若干多入口测试镜像（`relibc-suite-*`、`sortix-suite-*`），共享一次 `relibc-rs` 编译与装载。
4. **分离静态符号解析与按输入动态路径审计 + 差分失败三向归因**：
   - **构建期静态符号解析检查**：扫描转译后 AST 全部控制流分支（包括互斥的 `if` 和 `else` 分支以及未触发的错误处理分支）声明引用的所有外部 C 符号，要求**每一个符号**均静态绑定到 `relibc-rs` 的真实目标实现，零隐式桩函数绑定；
   - **运行期动态路径审计**：不机械要求互斥分支的符号在单次输入下同时命中，而是按当前测试输入指定**本次必经的关键库/内核调用、禁止命中的回退路径**、保留的程序内原始断言、错误分支 `errno`、标准输出与退出码；
   - **差分失败三向归因**：当 KMiri 结果与期望文件或原生 QEMU Redox 运行记录不一致时，按固定顺序分流排查——① `clang -E` / `c2rust` 转译偏差（类型宽度、可变参数提升、宏展开问题）；② 上游测试自身对未声明环境/时序的假设或测试缺陷；③ `relibc-rs`、守护进程或内核中的真实语义错误与未定义行为（UB）。

## 分阶段实施路线图
r[userspace-redesign.roadmap]

遵循“先统一清单并做小规模 C 转译试点，再拆出两个可独立验收的底层原型并保留既有 11 个 ID 回归基线，最后迁移基线、接入真实服务并按实测决定快照推广”的渐进风险控制顺序，分为八个阶段：

| 阶段 | 主题 | 前置依赖 | 核心交付 | 解锁与验证范围 | 验收红线 |
| --- | --- | --- | --- | --- | --- |
| **Phase 0** | 测例清单治理与 C 转译试点（**已完成**，见[实施记录](kernel-userspace-redesign/phase0.md#r-userspace-redesign.phase0.overview)） | 无 | 声明式 `manifest.toml`（含 `source_language`/`translation`/`actual_path`/`audit_level`/`backend_notes` 正交字段）、上游自动同步脚本、KMCP v1 协议与 `tool/kmiri-c2mir`；**完成 5 个 C 转译试点** | 盘清 `relibc` 316 + 清单外 29 + 单测 64 + `ACID` 49+10 + `Sortix` 2,171 + `RedoxFS` 53 全量账本；5 项 `c2rust` 试点全部两轮 L1 通过，首次暴露并修复 `relibc` `fcntl` 可变参数 UB（#08） | 增删测例零手工改多处配置；不适用项保留分母与明确原因；试点用例静态绑定与动态路径审计分离跑通 |
| **Phase 1** | 原型一：多产物 MIR 装载与静态隔离（**已完成**，见[实施记录](kernel-userspace-redesign/phase1.md#r-userspace-redesign.phase1.overview)） | Phase 0 | 单 `TyCtxt` 极薄合成根驱动 + `KmiriImageDescriptor` + `ImageId`/`LoadedInstance`/`AddressSpaceId` 隔离；**保留现有 11 个 ID 旧入口作回归基线不动** | 单内核交替及并发运行两个独立编译的最小用户程序 | ① 两个 `e_entry` 相同映像正确分流；② 同一映像双进程静态区隔离且经静态函数指针间接调用正确；③ 改用户程序不重编内核；④ 用户 UB 精准定位到各自源码 |
| **Phase 2** | 原型二：页表支撑的真实用户指针与三层内存 | Phase 1 | `LogicalObject` / VMA / `PhysicalFrame` 分离建模、零副作用缺页暂停与跨页 `progress`、`kern_miri_u_obj_*` 记账与 `fork` 冻结快照原型 | 最小用户程序直接将真实用户虚拟地址传入 `syscall` | 并排通过：① 可恢复 CoW 缺页与跨页拷贝第二页缺页；② 8 KiB 跨两页对象部分 CoW 与父端释放；③ `MAP_SHARED` 别名竞争与同步；④ 内核 `usercopy` `EFAULT`；⑤ 已释放映射页对象 UAF 与 `munmap` 同址重映射 UAF |
| **Phase 3** | 正式 `relibc` `arch/kmiri` 与 11 个基线 ID 迁移 | Phase 1、2 | 建立 `relibc`/`generic-rt`/`redox-rt` 正式 `arch/kmiri` 与纯 Rust `libm`（单标数学后端）；**逐项迁移现有 11 个运行器 ID 与旧基线对照**，全部对齐后再移除 `prepare.py`/`transport.rs`/旧静态入口 | 11 个现有 ID + 2305 字节读写边界 + 65 个顺序锁地址回归 + `relibc` 纯库/内存/数学/格式化等约 150+ 项与 64 项库内单测 | 11 个基线 ID 全部在零字符串补丁、零 `0x1700` 缓冲下对齐通过；2305 字节读写与 65 锁顺序创建销毁通过；保留既有 7 处 UB 回归能力 |
| **Phase 4** | 接入真实 Redox 守护进程与快照实测评估 | Phase 3 | 编译并在线运行真实 `procmgr`、`redoxfs`/`ramfs`、`nulld`/`randd`；保留 `redox-rt::proc::fork_inner` 全部内核句柄操作；删除内核 `0xfffa..0xffff` 与 `CHILDREN`；启用 `kmiri-testd` 与宿主快照测量 | 进程 `fork`/`exec`/`waitpid` 全集、进程级 `pthread_atfork`、线程同步 17 项、文件目录 34 项 | `procmgr` 与 `redoxfs` 原码运行无假桩；通过父先退出/子先运行/失败撤销三种 `fork` 调度；`T0`/`T1`/`T2` 三时点相对就绪增量归零；产出 `write`/文件/`thread_fork` 四段耗时与冷启动等价比对报告 |
| **Phase 5** | 信号投递、`sigaltstack` 与 `setjmp`/`longjmp` | Phase 4 | 嵌套信号流压栈与 `kern_miri_u_sigreturn`、`kern_miri_u_setjmp`/`longjmp` 帧回退与悬空帧 UB 检查 | `relibc` 信号与非局部跳转组 61 项 | 覆盖 `SA_RESTART`、`SA_SIGINFO`、`sigaltstack`、`killpg`、`WIFSIGNALED` 及 `longjmp` 返回已退出帧的 UB 诊断 |
| **Phase 6** | 事件、终端、IPC 服务与 `kmiri-c2mir` 批量覆盖 | Phase 5 | 在线接入 `ipcd`、`ptyd` 与内核 `event:`；全量编译运行 `c2mir` 多入口套件 | `relibc` 网络/事件/终端 27 项收官，并批量推进 `Sortix os-test` | `poll`/`select`/`epoll`、Unix 域套接字（含 `SCM_RIGHTS`）、`forkpty` 通过三时点资源增量检查 |
| **Phase 7** | Rust `std` 与上游 Rust 测试零修改（阶段 4 & 5） | Phase 4–6 | 打通 `-Zbuild-std=std` 的 `x86_64-unknown-redox` 用户产物构建；零修改编译运行上游 `ACID` 与 `RedoxFS` 挂载测试 | `ACID` 49 项中全部非内联汇编项、`RedoxFS` 7 项 `with_mounted` 集成测试 | 上游测试源码字节级零修改验证，完整归档覆盖率与新暴露 UB |

## 四层改造任务清单
r[userspace-redesign.tasks]

以下将各阶段工作拆解为面向 **`kmiri`、`redox`、`relibc-rs`、`Rust 测例`** 四个仓库/模块的工程改造清单，明确每一层的删除项、新增项、接口签名与验证标准。

### `kmiri`：解释器与机器模型怎么改
r[userspace-redesign.tasks.kmiri]

1. **单 `TyCtxt` 多产物装载器与三层身份管理（`src/shims/kmiri_user_flow.rs`、`src/mirch/config_toml.rs`）**
   - 在机器描述中新增 `[[user.binary]]` 配置段，字段包含 `name`、`build_id`、`rlib_crate`、`elf_path`。
   - 定义 `KmiriImageDescriptor`、`ImageId`、`LoadedInstance`（持有 `load_bias`、静态段 `DefId -> UserVAddr` 映射、重绑定后的函数指针与 TLS 模板偏移）与 `AddressSpaceId`。
   - 拦截用户产物 `static` `DefId` 的全局求值，按 `LoadedInstance` 在目标进程用户页表上独立物化，并将静态数据中的内部指针与函数指针绑定到本实例与本 `ImageId` 的 `Instance<'tcx>`；外部 `extern "C"` 符号仅在本产物描述符表内解析，不串入内核或其他映像。
2. **三层用户内存模型、零副作用缺页与冻结 `fork` 快照（`src/mirch/page_table.rs`、`src/alloc_addresses/`、`src/shims/kmiri_user_flow/`）**
   - 分离维护进程级 `LogicalObject`（连续虚拟范围、`AllocId`、跨页 Tree Borrows 树）、VMA（`Private`/`MAP_SHARED`、`munmap` 即失效旧对象）与 `PhysicalFrame`（字节及 `MAP_SHARED` 共享初始化/来源/`VClock`）。
   - 在用户流访存与原子 RMW/CAS 执行前完成跨页权限预检，确保缺页暂停时零副作用、恢复后只提交一次；对跨页整块拷贝/填充在 `Stop` 中保存已提交偏移 `progress`，恢复后从 `progress` 继续；`user_walk` 放行后继续强制执行对象存活与借用检查。
   - 实现 `kern_miri_u_fork_prepare` 同步冻结不可变 `FrozenForkSnapshot`（连同子进程私有 `LogicalObject` 的独立 `AllocId` 与克隆借用树）、`kern_miri_u_fork_abort` 失败撤销，以及子上下文首次调度时的快照安装；内核向用户页写入时同步更新物理帧的初始化位图与来源元数据。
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

       // 进程、线程与映像交接（两阶段冻结/撤销）
       fn kern_miri_u_fork_prepare() -> u64;
       fn kern_miri_u_fork_abort(snapshot_id: u64);
       fn kern_miri_u_thread_spawn(
           entry: extern "C" fn(*mut u8) -> !,
           arg: *mut u8,
           stack_sp: usize,
           tls: usize,
       ) -> usize;
       fn kern_miri_u_exec_bind(ctx: usize, build_id_ptr: *const u8, build_id_len: usize, load_bias: usize);

       // 信号恢复与非局部跳转
       fn kern_miri_u_sigreturn() -> !;
       fn kern_miri_u_setjmp(env: *mut u8) -> i32;
       fn kern_miri_u_longjmp(env: *const u8, val: i32) -> !;

       // 快照分支测例派发
       fn kern_miri_u_next_case(buf: *mut u8, cap: usize) -> usize;
   }
   ```

4. **信号栈压入、`setjmp`/`longjmp` 帧回退与渐进退役旧特判**
   - 复用 `UserFlows::contexts` 的每上下文流栈结构实现嵌套信号流与 `kern_miri_u_sigreturn`；实现 `setjmp`/`longjmp` 帧令牌校验（含已返回帧 UB 诊断）与 Tree Borrows 保护器清理。
   - 在 Phase 3 完成 11 个基线 ID 迁移对齐后，再逐步退役 `.kmiri_process` 链接段特判与旧的 `kern_miri_u_load/store/cas` 搬运接口，保留既有帧快照、借用保护与竞争时钟修复。
   - **定向验证**：在 `kmiri/tests/{pass,fail}/kmiri/` 补齐全部原型正反例——同 `e_entry` 双映像与同映像双进程静态函数指针调用、跨两页 8 KiB 对象部分 CoW 与父端释放、`munmap` 同址重映射旧指针 UAF、已释放映射页 UAF、内核 `usercopy` `EFAULT`、三种 `fork` 调度（父先退/子先跑/失败撤销）、信号嵌套与 `SA_RESTART`、`longjmp` 悬空帧 UB。

### `redox`：内核移植层与基础系统服务怎么改
r[userspace-redesign.tasks.redox]

1. **内核移植层回归纯硬件抽象（`Redox/src/startup/memory/kmiri/`、`rmm/`）**
   - **分步移除旧桩**：在 Phase 1–2 保留旧入口作对比基线；Phase 3–4 完成迁移与真实 `procmgr` 验收后，彻底删除 `user.rs` 中拦截 `0xfffa..0xffff` 的私有分支、`CHILDREN` 静态表、`wait_child`、`fork_task`、`start_thread` 引导桩，以及 `Redox/Cargo.toml`、`build.rs`、`kmiri.sh` 中的 `cfg(kmiri_program)` 静态链接逻辑。
   - **完善标准硬件陷入闭环**：
     - `user_step` 循环仅分派真实硬件事件：`SYSCALL` 全部直通原生 `syscall::handle`；`PAGE_FAULT` 直通原生 RMM 缺页与 CoW 处理；`INTERRUPT` 直通定时器、IPI 与 VirtIO 中断处理及抢占调度。
     - 在上下文结构与切入/切出用户态路径中保存与恢复每线程的用户 TLS 基址寄存器（对应真机 `FSBASE`/`TPIDR_EL0`）。
     - 对接 Redox 原生信号投递路径，按真实协议向用户页写入 `Sigcontrol`/`SigStack` 并将上下文 `pc` 切换至用户注册的 `sighandler_function`；保留此前修复的私有 futex 键值、`UserScheme::kreadoff` 短读回填与 scheme 断开唤醒。
2. **接入上游真实 Rust 守护进程（`Redox/redox-os` 与 `base` 仓库）**
   - 将 `redox-os/base` 纳入固定提交的源码清单与导出脚本（与 `relibc`、`redoxfs` 同样受提交校验与离线构建约束）。
   - 独立预编译以下核心守护进程并打包到内存 `initfs`：
     - `bootstrap` 与 `procmgr`（负责进程/线程句柄分配、PID/PGID/会话、`waitpid` 全选项、信号路由与权限检查、孤儿收养）；
     - `redoxfs` 与 `ramfs`（负责持久化测试卷与 `/tmp` 隔离工作目录）；
     - `ipcd`（负责 Unix 域套接字、`SCM_RIGHTS` 描述符传递与 `sys_shm`）；
     - `ptyd` 以及 `nulld`、`zerod`、`randd`、`logd` 等基础设备 scheme。
3. **提供两档标准化机器与启动镜像配置**
   - 在 `Redox/redox-os` 下维护 `kernel-min.toml` 与 `redox-std.toml` 两份机器描述，淘汰按测例硬编码 `client_count()` 的做法。
   - **定向验证**：保持原有内核 25 项单测、双核 SMP、AArch64 启动与 VirtIO 块设备回归；新增 `redox-std` 冷启动至 `kmiri-testd` 就绪（`T0`）并完成一次经真实 `procmgr` + `redox-rt::proc::fork_inner` 的 `fork + exec + waitpid` 闭环及 `T0`/`T1`/`T2` 三时点资源核对。

### `relibc-rs`：系统库、`redox-rt` 与 Rust `std` 后端怎么改
r[userspace-redesign.tasks.relibc]

1. **在迁移对齐后移除构建期源码字符串补丁与传输代理**
   - Phase 3 完成现有 11 个 ID 逐项迁移与回归比对后，删除 `Redox/relibc/kmiri/prepare.py`、`threads.py`、`transport.rs`、`thread_transport.rs`、`runtime.rs`。构建 `relibc-rs` 不再复制改写源码树，不再抹除 `#[unsafe(no_mangle)]` 或篡改 `target_os`。
2. **新增正式的纯 Rust `arch/kmiri` 架构层（仅替换真实硬件汇编）**
   在 `src/arch/kmiri/`、`generic-rt/src/arch/kmiri/`、`redox-rt/src/arch/kmiri/` 下以 `--cfg kmiri_arch` 启用（同时保持 `target_os = "redox"`）：
   - **`syscall.rs`**：将 `syscall0..syscall6` 映射为 `kern_miri_u_syscall`，零缓冲区拷贝，直接传递真实用户指针；
   - **`tls.rs`**：将读取与设置线程指针的汇编替换为 `kern_miri_u_tls_get` / `kern_miri_u_tls_set`，100% 保留 `src/ld_so/tcb.rs` 中 `Tcb::new` 基于真实页映射创建 TCB 与静态/动态 TLS 块的逻辑；
   - **`start.rs`**：提供纯 Rust `_start(sp: usize) -> !`，直接将真实用户栈指针交给原生 `relibc_start(sp)`，自动贯通 `argc`/`argv`/`envp`/`auxv`、`.init_array` 构造函数、主程序调用，以及返回后的 `exit()` → `atexit` → `stdio` 全流刷新 → `_exit(status)`；
   - **`fork_clone.rs`**：仅替换 `redox-rt/src/arch/` 中的 `__relibc_internal_fork_wrapper` 与 `__relibc_internal_rlct_clone` 汇编跳板，对接 `kern_miri_u_fork_prepare`/`fork_abort` 与 `kern_miri_u_thread_spawn`，**完整保留 `redox-rt/src/proc.rs` 中 `fork_inner` 操作内核文件表、Grant 地址空间、上下文与 `start` 句柄的全部 Rust 代码**；
   - **`signal.rs`**：用纯 Rust 实现 `__relibc_internal_sigentry`，读取用户栈上的 `SigStack` 并调用 `redox-rt::signal` 原生分派器，结尾调用 `kern_miri_u_sigreturn`；
   - **`setjmp.rs`**：`setjmp`、`longjmp`、`sigsetjmp`、`siglongjmp` 对接 `kern_miri_u_setjmp` / `kern_miri_u_longjmp`，并在 `sig*` 变体中调用原生 `sigprocmask` 保存恢复信号掩码。
3. **分配器对象记账与纯 Rust 数学后端**
   - 在 `dlmalloc-rs` 包装层的 `malloc`/`calloc`/`realloc`/`free` 边界，在 `cfg(kmiri_arch)` 下插入 `kern_miri_u_obj_born`/`died`/`realloc` 钩子。
   - 在 `Cargo.toml` / `build.rs` 中，启用 `kmiri_arch` 时跳过 C 语言 `openlibm` 编译，将 `src/header/math/` 绑定到纯 Rust `libm` crate，并在运行报告 `backend_notes` 中显式标记 `math_backend = "rust-libm"`。
4. **修复 `relibc` 自身的已知缺陷并恢复进程级静态语义**
   - 修复 `src/header/pthread/mod.rs` 的 `pthread_atfork`：改为进程级锁保护的全局注册表；`fork` 时快照回调列表并释放锁，按 POSIX 顺序执行 `prepare`（逆序）、`parent`（正序）、`child`（正序），底层创建失败时补调 `parent` 清理并保持 `errno` 不变。
   - 保持 `RNG`、`RNG_SAMPLER`、`PROC_CONTROL_STRUCT`、`CLONE_LOCK`、`FILETABLE`、`CWD`、`UMASK`、`OS_TID_TO_PTHREAD`、`KEYS` 原生的进程级静态定义，不再错误降级为 `#[thread_local]`；保留既有 `pthread` 布局与 `pthread_join` 借用修复。
5. **验证用户态 Rust `std` 链接**
   - 使用 `cargo check` / `cargo build --target x86_64-unknown-redox -Zbuild-std=std,panic_abort` 验证最小 `std` 程序（`std::fs::write`/`read`、`std::thread::spawn`、`std::process::Command`）能够直接链接 `arch/kmiri` 版 `relibc-rs` 产出完整用户产物。

### `Rust 测例`：原生套件、C 转译流水线与运行器怎么改
r[userspace-redesign.tasks.tests]

1. **单一声明式测例总表（`Redox/redox-os/tests/manifest.toml`）**
   - 编写同步工具自动从 `relibc/tests/Makefile.kmiri.mk`、`ACID` 注册表与 `Sortix os-test/misc/suites.list` 提取全部上游 ID，淘汰分散在 `kmiri.sh`、`console.rs` 与 `kmiri-case.py` 中的五处手工登记表。
   - 每条记录正交声明：`id`、`suite`、`source`、`source_language`、`translation`（`none` / `handwritten-rust` / `c2rust`）、`actual_path`、`audit_level`（`L0`–`L3` / `raw-abi` / `pending` / `not-applicable`）、`backend_notes`、`profile`（`kernel-min` / `redox-std`）、`fixtures`（初始文件/目录/权限/符号链接、`argv`、`envp`、`stdin`、`zoneinfo`、`/etc/hosts`）、`oracle`（期望退出码、`expected/*.stdout`、按输入指定的必经调用与禁止回退路径）以及 `na_reason`（不适用项仍保留在上游总分母中）。
2. **自动化 C→Rust 转译与静态/动态分离审计器（`tool/kmiri-c2mir/`）**
   - Phase 0 先对 3～5 个代表 C 用例做端到端试点（覆盖纯库函数、`ERROR_IF` 宏、可变参数调用与失败 `errno` 路径），再推广至全量 `relibc/tests` 与 `Sortix os-test`：
     - 调用 `clang --target=x86_64-unknown-redox -nostdinc -isystem relibc/include -E` 预处理并保留完整宏展开断言；
     - 调用 `c2rust transpile` 生成独立模块，自动将 `main` 重命名为唯一函数并按组聚合为多入口镜像，通过产物内 `extern "C"` 直连 `relibc-rs`；
     - **构建期静态符号解析检查**：扫描转译模块 AST 所有分支引用的外部 C 符号，核实每个符号均解析到 `relibc-rs` 真实实现（即使单次输入不会走遍 `if`/`else` 两支）；
     - **运行期动态路径审计与三向归因**：按当前输入核对必经调用、禁止回退路径、原始内部断言、错误分支与输出；差分不一致时按“转译偏差 / 上游测试问题 / 系统库或内核 UB”分类归档。
3. **原生 Rust 套件零修改接入（`ACID`、`RedoxFS`、`relibc` 内部单测）**
   - 上游 `ACID` 直接作为独立用户产物编译，通过 `argv` 传入测试名运行 49 项注册测试中的全部非内联汇编项；仅将依赖硬件专用指令的少数项（如 `avx2`、`direction_flag_int`、`rtsig_avx_preservation`）在 `manifest.toml` 中保留分母并标注 `not-applicable (inline-asm)`。
   - 在 `redox-std` 环境下直接运行 `RedoxFS` 的 7 项 `with_mounted` 集成测试，验证真实挂载与文件映射行为。
   - 为 `relibc` 库内 64 项 `#[test]` 生成测试入口镜像，纳入独立分类统计并随 `relibc-rs` 改动定向复测。
4. **客体快照运行器（`kmiri-testd`）与宿主编排器（重构 `kmiri-case.py`）**
   - `kmiri-testd` 在核心服务就绪后采样基线 `T0`，按分支载荷创建独立工作目录、布置文件与环境变量、绑定 `stdin`/`stdout`/`stderr`、`fork + exec` 被测二进制连跑两轮，在两轮回收后分别采样 `T1`、`T2`，核对被测 PID、句柄与等待者清理干净且相对就绪基线的资源增量归零。
   - 宿主 `kmiri-case.py` 统一支持单项冷启动调试、单项附着快照复现与按组快照批跑，同时输出四段耗时明细与同种子冷启动/快照一致性报告，并提供脚本自动同步更新本书的逐例覆盖表。

## 关键权衡、边界与不适用范围
r[userspace-redesign.tradeoffs]

1. **真实微内核服务与快照摊销的耗时权衡（待实测验证）**
   - 冷启动 `procmgr` + `redoxfs` + `ipcd` + `ptyd` 的单次开销高于裸内核脚本；通过独立预编译免除每例重编内核、并在 `T0` 处执行宿主 `fork` 快照，目标是把多守护进程启动开销摊销到每批次一次。由于用例内部的 `fork`、CoW、解释执行和审计耗时仍随用例变化，Phase 4 将以 `write`、在线文件操作、`thread_fork` 的四段实测数据与冷启动等价核对结果决定各分组是否启用快照批跑。
2. **三层用户内存模型 vs 帧局部快速槽的性能权衡**
   - 并非把 MIR 的每个临时标量都塞进页表模拟：只有全局段、堆对象、TLS/TCB、显式 `mmap` 页以及被取址的栈局部变量落入用户虚拟页走 `user_walk`，其余标量局部变量保持在 Miri 原生帧局部槽中，从而在不牺牲语义完整性的前提下控制解释开销。
3. **不纳入 MIR 解释目标的明确边界**
   - 原生机器码动态链接器 `ld_so` / `dlopen` 对外部 `.so` 机器码的重定位与执行；
   - CPU 专用指令集与标志位汇编测试（如 `ACID` 的 `avx2`、`direction_flag_int`、`rtsig_avx_preservation`）；
   - C++ 运行时与异常展开 ABI（`*.cpp` 测试）；
   - 把解释器虚拟时间当作原生性能吞吐基准（如 `ACID` 的 10 个 `benches` 仅作功能与内存安全压力验证，不作性能结论）。

上述四类项目在 `manifest.toml` 与本书统计中均保留上游总分母并明确标注为 `not-applicable` 或单列验证口径，确保所有覆盖率指标可追溯、可复核、无水分。
