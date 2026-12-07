# 核心设计

本章说明 KMiri 怎样让 Miri 理解内核管理的内存和执行过程。Miri 解释执行 Rust MIR，检查执行路径上的未定义行为；它原本面向普通用户态程序（见[引言](intro.md#r-intro.background)），并不自带物理内存、MMU、内核线程或设备模型。KMiri 通过 Mirch 伪架构、地址/对象映射以及一组内核通知接口补上这些语义。

接口与实现现状以 KMiri commit `adf3e0f9ad90c0fa051d63790d0e2de65526bd24` 为准；星绽接口以 `f1c77e7827f9c7fe256ce73dea0bed2a1d70a13b` 为准。三种内核的接入并不等同：星绽有页表、页状态和堆对象生命周期通知；BlueOS 的 KMiri 板关闭页表，以 pool 和对象通知建模 allocator；当前 Tock 板主要使用固定地址区域配置。下文说明的是模型提供的语义，不等于完整硬件仿真。

## 设计思路：Mirch 伪 CPU 架构
r[core.approach]

普通 Miri 跑不了内核，根本原因是内核要直接操作硬件：建立页表，在指定的物理页上存放数据，自己切换线程的栈。在真实机器上，这些事情靠汇编和 CPU 完成；Miri 不能解释汇编，也没有“物理内存”“页表”“CPU”这些概念。

Rust 内核本来就要支持多种 CPU 架构，通常把与硬件相关的代码集中在架构层（如 `arch/x86`、`arch/riscv`）。KMiri 利用了这一点：它定义了一种只存在于解释器中的伪架构 **Mirch**，内核像移植到新架构一样，为 Mirch 写一个架构层。与真实架构不同，这个架构层完全用 Rust 编写，原本要靠汇编完成的硬件操作，改为调用 KMiri 提供的接口（Shims）。

![内核在真实硬件上与在 KMiri 中运行的分层对照](images/core-layers.svg)

这样一来，架构层以外的内核代码（内存管理、页表管理、调度器等）尽量保持原样，并在 Miri 中解释执行。需要替换或接入的部分主要是无法由 Miri 执行的汇编、CPU 状态和硬件事件。星绽有较完整的 Mirch 架构层；BlueOS 和 Tock 的适配范围及入口不同，不能据此假设它们已有相同的页表、线程或并发覆盖，见[适配路线图](overview.md#r-overview.adaptation)。

Mirch 需要替代真实硬件提供几项能力，下表也是本章其余各节的顺序：

| 内核要做的事 | 普通 Miri 缺什么 | KMiri 的设计 |
| --- | --- | --- |
| 按物理地址管理内存 | 对象地址由解释器随意分配，没有“物理内存” | [伪物理内存](#r-core.memory)：预留一块内存作为物理内存 |
| 分配页、决定页的用途、回收页 | 不知道一页现在能不能用、用来存什么 | [页状态跟踪](#r-core.page-state)：为每页记录状态，由内核通知变化 |
| 用页表把虚拟地址映射到物理地址 | 只有一种地址，没有翻译这一步 | [页表模型](#r-core.page-table)：按内核设置的页表翻译地址 |
| 在自己管理的页上创建对象 | 对象只能由 Rust 运行时创建 | [地址感知的分配](#r-core.allocation)：在页上按需创建 Miri 对象 |
| 注入中断并运行设备/定时器路径 | 没有内核 IRQ、虚拟时间或设备寄存器语义 | 受限的 IRQ、虚拟时钟和设备模型；详见[中断设计](interrupt/v2.md)、[SMP 设计](smp/design.md)及[机制支持清单](roadmap/2026-12-07.md) |
| 创建线程并在线程间切换 | 只认识 pthread 这类用户态接口 | [内核线程模型](#r-core.thread)：内核通知创建与切换 |
| 在多个 CPU 上运行、使用 CPU-local 数据 | 没有 CPU 的概念 | [SMP 与 CPU-Local](#r-core.smp)：模拟多个 CPU |

内核需要通知 KMiri 的全部接口汇总在 [Shims API](#r-core.shims) 一节。

这些设计合在一起，决定了内核用一个地址访问内存时会发生什么：

![KMiri 中一次内存访问的处理过程](images/core-access-path.svg)

有页表的配置中，KMiri 先按当前模拟页表把虚拟地址翻译为物理地址；无页表配置按身份地址处理。之后按地址查找活跃对象、typed-page slot、`[[kalloc]]` 区域或 `[[pool]]` backing，并让合法 Rust 对象访问继续接受 Miri 检查。未分配页、非 RAM 区域、对象已释放和设备窗口分别走不同诊断路径；并非所有未映射访问都会模拟成硬件 page fault。根页表、页状态和对象生命周期由内核及配置提供。

## 伪物理内存
r[core.memory]

### 设计
r[core.memory.design]

在普通 Miri 中，栈变量、static 和堆对象都是解释器内部的对象（`Allocation`）。它们的地址由 Miri 分配，只保证彼此不重叠，因为用户态程序不关心对象具体在哪个地址。内核则不同：它把内存看作一段按物理地址编号的页，自己决定哪一页放页表、哪一页给 slab 分配器，并且直接拿地址访问。地址没有真实含义，内核的这些操作就无从执行。

所以 KMiri 在解释器里预留一块连续 backing，作为内核看到的伪物理内存，物理地址就是这块 backing 的偏移。memory map 还会标出可用 RAM 与 reserved/non-RAM 区域。整体可理解为两个主要区域（下图右侧）：

* **内核代码区**：容纳启动页表、内核 static、CPU-local 副本及模拟线程栈等解释器对象，并映射到配置的内核虚拟地址范围。
* **物理地址 backing**：保存页分配器管理的页、固定地址 `[[kalloc]]` 区域和 `[[pool]]` allocator 区域；其中 reserved/non-RAM 范围由 memory map 标出。

![普通 Miri 与 KMiri 的内存与地址对比](images/core-memory.svg)

KMiri 主要扩展对象地址解析与创建来源：对象可以落在伪物理内存的指定地址；内核也可以通过页/对象 shim 声明 allocator 生命周期。Miri 仍负责对象内存访问的初始化、边界、provenance、借用和数据竞争检查。

伪物理内存的大小、内核代码区的划分，以及内核代码区映射到的虚拟地址，都可以在配置文件中调整，以适应不同内核的地址布局。

### 实现
r[core.memory.implementation]

页大小固定为 4 KiB。配置可开启或关闭页表：启用时页状态由 memory map 初始化，可用 RAM 页为 `Unused`，reserved/空洞为 `NonRam`；关闭时按身份地址处理，当前不建立逐页状态表，因此没有 page-state 检查。`[[kalloc]]` 描述固定地址区域，可预载文件内容；`[[pool]]` 描述内核 allocator 管理的一段内存，KMiri 将其作为 pool backing，并可在收到对象通知时建立更内层的对象 allocation。BlueOS 使用 pool；当前 Tock 板配置主要使用 kalloc。

<details>
<summary>源代码</summary>

[物理内存配置][phys-config]、[KMiri 配置字段][toml-config]、[内存 backing 与 memory map][physical-memory]、[Tock 板配置][tock-config]、[BlueOS 配置][blueos-config]

</details>

## 页状态跟踪
r[core.page-state]

### 设计
r[core.page-state.design]

真实硬件不关心一页内存是否已经分配、用来做什么，只要地址有效就允许读写。而内核中很多环境级 UB 恰恰出在这里：使用已经释放的页，把同一页同时当作两种东西用，或者把还没准备好的页当成页表。所以 KMiri 给每一页附加一个真实硬件上没有的状态，并要求内核在改变页的用途时告诉解释器。

![页状态转换](images/core-page-state.svg)

* **Unused**：未分配。
* **Untyped**：已分配，但还没说明里面放什么。内核拿到页后可以先清零或按字节写入，但还不能当作 Rust 对象来用。
* **Typed**：已声明用途。改用途时内核同时给出 *slot 大小*，决定这一页怎样切成 Rust 对象：例如给 slab 分配器的页按对象大小切分，页表页按 8 字节（一个页表项）切分。每个 slot 对应一个 Miri 对象。用途由 `TypedKind` 标识。
* **NonRam**：不属于可用 RAM 的洞或保留区域；不会被 KMiri 当作可分配 backing。

`Typed` 页还会记录用途：当前包括 Slab、PageTable、Stack、Interpreter 和 CpuLocalCopy。`Interpreter` 用途标识解释器侧的对象页；CPU-local section 的副本使用 `CpuLocalCopy`。

状态只能沿图中箭头转换：分配要求页处于 Unused，改用途要求页处于 Untyped，释放把 Untyped 或 Typed 页变回 Unused，并删除页上的所有对象。不符合的通知（例如重复分配同一页、释放未分配的页）报告为页状态 UB，报告中给出物理地址、页号以及期望和实际的状态。

有了页状态，整页的释放后使用也能被发现：页释放后，页上的对象随之删除，之后再用旧地址访问就找不到对象。

Untyped 页上没有 Rust 对象，内核要用专门的接口读写它（如 `kern_miri_copy_untyped`）。复制时解释器检查两端都是 Untyped 页，并连同“哪些字节已初始化”一起复制，不会因为一次复制就把未初始化的数据当成已初始化。

### 实现
r[core.page-state.implementation]

* 星绽已接入页分配、改用途和释放通知，释放页时 KMiri 会删除页上对象及初始化记录。覆盖范围取决于适配代码是否对每条内核释放路径发出通知；漏通知会让页状态与内核实际状态失去同步。
* Untyped 页支持清零、写字节、复制；复制同时维护初始化状态，并拒绝复制带有指针 provenance 的字节。`kern_miri_read_u8_untyped` 和 `kern_miri_write_u8_untyped` 仍只有内核侧声明，没有对应解释器 shim。

<details>
<summary>源代码</summary>

* [页状态定义][src1]、[状态检查与报错][src2]、[释放时的清理][src3]
* [分配 / 释放 / 改用途入口][src4]、[Untyped 复制][src5]
* 星绽调用：[页分配][src6]、[slab 改用途][src7]、[页表页改用途][src8]
* 测试：[重复分配][src9]、[复制未初始化数据][src10]、[复制已初始化数据][src11]

</details>

## 页表模型
r[core.page-table]

### 设计
r[core.page-table.design]

内核用页表决定一个虚拟地址对应哪个物理地址：同一个物理页可以有多个虚拟地址，映射也会随时改变。普通 Miri 只有一种地址，没有翻译这一步。如果 KMiri 不模拟页表，内核把页映射错了，或者映射到了不该映射的页，解释器都察觉不到。

**页表格式。** Mirch 作为一种架构，规定了自己的页表格式：4 级页表，每项 8 字节，页大小 4 KiB。这与常见的 64 位架构一致，内核原有的页表代码基本可以直接复用。内核创建页表页、填写页表项的代码都作为普通 Rust 代码被解释执行，并接受检查。

**根页表。** 真实 CPU 用一个寄存器保存当前页表的根地址（如 x86 的 CR3）。Mirch 用两个接口代替这个寄存器：内核切换页表时调用 `kern_miri_set_root_page_table`，需要读取时调用 `kern_miri_get_root_page_table`。

**启动页表。** 内核启动初期通常用汇编建一张临时页表，之后才进入 Rust 代码。KMiri 无法执行这段汇编，所以在开始解释前替内核建好一张启动页表：映射内核代码区，并提供一段线性映射供早期初始化使用。之后内核建立并切换到自己的完整页表。

**地址翻译。** 内核把一个整数地址当作指针使用时（例如由物理地址换算出虚拟地址再访问），KMiri 按当前根页表逐级查找，得到物理地址，再进入页状态和对象查找（见[本章开头的访问过程图](#r-core.approach)）。

### 实现
r[core.page-table.implementation]

页表模型负责地址翻译，不是完整 MMU 仿真。当前边界如下：

* **不检查读写权限。** Mirch 设计中页表项有可读、可写位，但当前翻译只看“映射有效”和“大页”两位。通过只读映射写入目前不会报错。
* **翻译失败。** 页表查不到映射时，只对内核代码区和启动页表的线性映射尝试回退；其它地址保持未解析，通常会以 dangling/no allocation 形式报错。因而不能笼统认为未映射访问都会被当成硬件页故障报告。
* **映射一致性检查。** 设计目标是在内核修改页表后，检查是否出现了不该有的映射，例如 Typed 页被映射到用户空间，或同一个内核对象有两个内核虚拟地址。目前 KMiri 已经能察觉页表页被写入，但写入后的检查还是空的。
* **不模拟 TLB。** 真实 CPU 会缓存地址翻译结果，内核修改页表后必须刷新。KMiri 总是按页表的当前内容翻译，相当于缓存永远是最新的，所以“改了页表却忘记刷新 TLB”这类错误无法发现。
* **根页表是全局状态**，还不支持每 CPU 独立的根页表。

<details>
<summary>源代码</summary>

* [启动页表与地址翻译][src12]、[翻译失败时的回退][src13]
* [设置 / 读取根页表][src14] → [星绽调用][src15]
* [页表页写入的标记][src16]、[尚未实现的检查][src17]、[星绽 TLB 刷新（空操作）][src18]

</details>

## 地址感知的分配
r[core.allocation]

### 设计
r[core.allocation.design]

有了伪物理内存，就必须保证 Miri 中的每个对象都确实“住”在这块内存里，对象的字节就是伪物理内存对应位置的字节。否则会出现两份数据。例如内核用 `ptr::copy` 按地址把栈上的数组复制到某个页，如果这个数组的字节实际存在 Miri 自己的存储里，伪物理内存中那个地址就是空的，复制结果就是错的。

对象有两个来源，处理方式不同：

![KMiri 中对象的创建与生命周期](images/core-allocation.svg)

**内核在页上创建的对象。** 内核把页改为 Typed 时已经给出了 slot 大小。KMiri 通常不会立即为每个 slot 创建对象，而是在某个 slot 第一次被访问时，才创建一个与 slot 同样大小的 Miri 对象，地址就是该 slot 的物理地址。对由内核分配器单独管理生命周期的对象，适配层也可以在 slot 分配和释放时通知 KMiri，建立和结束对应的 Miri allocation；Asterinas slab 已使用这组接口。页被释放时，页上的剩余对象映射一起清理。

**Rust 运行时创建的对象，即栈变量和 static。** 它们仍由 Miri 按原有方式创建，KMiri 在它们第一次需要具体地址时，把它们搬到内核代码区中的对应位置。搬的不只是字节，还有“哪些字节已初始化”和“字节中的指针来自哪个对象”这两类信息，这样 Miri 之后的检查结果不受影响。

**栈空间回收。** 内核代码区大小有限。普通 Miri 不关心栈变量的地址会不会被重复使用，但在 KMiri 中，如果函数返回后不回收它用过的栈地址，地址很快就会耗尽。所以 KMiri 为每个线程记录栈地址用到了哪里：调用函数时记下当前位置，函数返回或展开时恢复，同时删除该函数的栈对象。

### 实现
r[core.allocation.implementation]

* 没有单独对象生命周期通知的 typed slot 仍由 KMiri 在第一次访问时懒创建，并随整页释放清理。Asterinas OSTD 的全局堆分配器会在分配返回和释放归还前通知 KMiri，按实际 `Layout` 建立/结束 heap object allocation，因此能检查“页仍在使用、堆对象已释放”之后的访问。见[内核内存分配建模](core-design/kernel-allocation.md)。

<details>
<summary>源代码</summary>

* [按 slot 创建对象][src19]、[在指定地址建立对象][src20]
* [栈对象搬迁][src21]、[static 搬迁][src22]
* [调用时记录栈位置][src23]、[返回时恢复][src24]、[删除对象][src25]

</details>

## 内核线程模型
r[core.thread]

### 设计
r[core.thread.design]

普通 Miri 也支持多线程，但线程是通过模拟 pthread 这类操作系统接口创建的。内核没有这些接口，因为它自己就是实现线程的一方：自己分配栈、保存上下文，由调度器决定下一个运行哪个任务。其中上下文切换通常用汇编写成，Miri 无法执行。

KMiri 让内核在两个时刻通知解释器，调度决策仍然完全由内核做出：

![内核线程创建与切换时内核与 KMiri 的分工](images/core-thread.svg)

* **创建任务时**，内核调用 `miri_create_new_thread`，传入任务、入口函数以及栈的位置和大小。KMiri 新建一个 Miri 线程，并记住它对应哪个任务。
* **调度器决定切换时**，内核调用 `miri_switch_to` 并传入目标任务，代替原来的汇编上下文切换。KMiri 等当前这条 MIR 语句执行完，再把正在执行的线程换成目标任务的线程。

由于调度决策来自内核自己的调度器，调度器代码本身也被解释执行、接受检查，KMiri 也不必为每个内核各写一套调度逻辑。

**栈。** 每个线程有独立的栈地址范围。内核通常自己为任务分配栈页，这时直接把范围告诉 KMiri；内核不提供时，由 KMiri 在内核代码区中分配。函数的局部变量仍由 Miri 按 MIR 创建，只是地址落在该线程的栈范围内（回收方式见[栈空间回收](#r-core.allocation)）。KMiri 不模拟汇编层面的栈帧布局。

### 实现
r[core.thread.implementation]

星绽已接入任务创建、普通切换与退出时的 `miri_switch_to_after_return`。KMiri 以栈范围识别内核线程；线程栈被释放或复用后再切回该线程会报告 UB。任务调度策略和任务生命周期仍由内核控制，KMiri 不替内核实现调度器。当前 Tock 适配没有接入内核线程切换；BlueOS 适配也没有接入这组线程接口。

<details>
<summary>源代码</summary>

* [创建 / 切换线程][src26]、[执行切换][src27]、[线程栈][src28]
* 星绽调用：[创建任务][src29]、[切换任务][src30]

</details>

## SMP 与 CPU-Local
r[core.smp]

### 设计
r[core.smp.design]

KMiri 模拟多个 CPU，有两个原因：一是内核本身有大量多核相关的逻辑和 CPU-local 数据，没有 CPU 就运行不起来；二是多个 CPU 交错执行，是让数据竞争等并发错误暴露出来的主要途径。

**怎样产生并发的执行顺序。** 每个 CPU 同时绑定一个活动线程；同一 CPU 上的线程由内核调度器切换。KMiri 在每个 MIR 基本块结束处，以 `[smp].switch_rate` 的概率选择另一个可运行 CPU 继续执行。执行由单个 Miri 引擎串行推进，这种调度是可复现的随机采样，不是真实并行，也不穷举所有交错。Miri 的数据竞争检查可在实际探索到的交错中发现竞争。

![普通 Miri 与 KMiri 的线程调度模型](images/core-smp.svg)

CPU 间的随机切换由配置项 `[smp].seed` 决定。固定内核版本、配置和 seed，就能复现同一条执行路径。

**启动其他 CPU。** 真实内核由主 CPU 通过特定的硬件机制唤醒其他 CPU。在 Mirch 下，内核调用 `kern_miri_start_cpu`，指定 CPU 编号、入口函数、参数和栈，KMiri 为该 CPU 创建第一个线程。

**CPU-local 数据。** 内核通常把 CPU-local 变量放进 `.cpu_local` 段，每个 CPU 一份副本，段的位置在链接时才确定。而 Miri 在链接之前就开始解释执行，不知道这个段在哪里。所以 KMiri 在内核代码区中预留了一块 CPU-local 区域，遇到要放进 `.cpu_local` 段的 static，就把它放在这块区域。真实架构用一个寄存器保存当前 CPU 的 CPU-local 基地址，Mirch 用 `kern_miri_set_cpu_local_base` / `kern_miri_get_cpu_local_base` 代替它。

### 实现
r[core.smp.implementation]

星绽已接入多个 CPU 启动、CPU 编号查询及 CPU-local 区域复制；CPU 数量可配置，默认 1。BlueOS 的 KMiri 配置可运行双 CPU，但其覆盖范围受该内核适配分支和内核代码路径限制。当前 Tock 配置按单核运行。设计、检测结果和局限见[多核并发检测的整体设计与进展](smp/design.md)。

## Shims API 设计
r[core.shims]

前面各节中，内核在关键时刻告诉 KMiri 发生了什么，靠的都是 Shims。Shims 是一组由解释器直接实现的函数：内核像调用普通 `extern` 函数一样调用它们，KMiri 不去解释函数体，而是更新自己的状态。

需要内核主动通知，是因为这些信息不在 Rust 代码的语义里：一页分给了谁、现在用来存什么、当前的根页表是哪张、下一个运行哪个任务。在真实机器上，它们要么只存在于内核自己的数据结构中，要么写在 CPU 寄存器里，解释器无从推断。KMiri 尽量只对这类事件要求通知，其余逻辑仍由内核原有代码完成（见[设计目标与原则](goals-and-principles.md)）。

不同内核用到的接口不同。星绽接入页、页表、对象、线程、CPU-local、IRQ 与 MMIO 等接口；BlueOS 使用 pool 与对象生命周期通知，并可启用 SMP 配置；Tock 主要依赖固定地址配置，页表和内核线程切换未接入。具体能力以各自适配分支为准。

### 接口一览
r[core.shims.overview]

| 分组 | 接口 | 内核何时调用 | KMiri 做什么 |
| --- | --- | --- | --- |
| 页管理 | `kern_miri_alloc_pages` | 页分配器分出页时 | Unused → Untyped |
| | `kern_miri_retype_pages` | 把页用作 slab、页表、栈等 | Untyped → Typed，记录 slot 大小 |
| | `kern_miri_dealloc_pages` | 页还给页分配器时 | 变回 Unused，删除页上的对象 |
| 内核对象 | `kern_miri_object_born`、`kern_miri_object_died`、`kern_miri_object_died_layout` | 分配器交出对象或回收对象时 | 建立或结束指定地址与布局的 Miri allocation |
| 对象重分配 | `kern_miri_object_realloc_begin`、`kern_miri_object_realloc_end` | realloc 前后 | 维持旧对象结束、新对象建立及复制关系 |
| 原始字节操作 | `kern_miri_zero`、`kern_miri_write_bytes` | 按页清零，或写入一段字节 | 写入字节，并记录这些字节已初始化 |
| | `kern_miri_copy_untyped` | 在 Untyped 页之间复制 | 复制字节和初始化状态 |
| | `kern_miri_copy` | 内核复制路径需要显式同步 KMiri 对象视图时 | 执行带对象语义的内核复制 |
| 页表 | `kern_miri_set_root_page_table`、`kern_miri_get_root_page_table` | 切换或读取当前页表 | 更新或返回根页表地址 |
| 线程 | `miri_create_new_thread` | 创建任务 | 新建 Miri 线程 |
| | `miri_switch_to` | 调度器切换任务 | 切换正在执行的线程 |
| CPU | `kern_miri_start_cpu`、`kern_miri_cpu_count`、`kern_miri_current_cpu` | 启动 CPU 或查询 CPU 状态 | 创建 CPU 初始线程并维护当前 CPU 上下文 |
| | `kern_miri_set_cpu_local_base`、`kern_miri_get_cpu_local_base`、`kern_miri_get_cpu_local_va` | 访问 CPU-local 数据 | 记录或返回 CPU-local 地址 |
| 中断 | `kern_miri_irq_disable`、`kern_miri_irq_enable`、`kern_miri_irq_is_enabled` | 保存、屏蔽或恢复本地中断状态 | 维护每 CPU 的中断使能状态 |
| | `kern_miri_register_irq_entry`、`kern_miri_irq_source_set_enabled`、`kern_miri_send_ipi` | 注册入口、控制中断源或发送核间中断 | 向解释器事件队列登记和投递 IRQ/IPI |
| 设备寄存器 | `kern_miri_mmio_read/write`、`kern_miri_port_read/write` | 访问 MMIO 或端口 I/O | 按配置的设备模型读取或更新寄存器状态 |
| 设备与时间 | 配置中的 IRQ tick、CLINT、virtio-mmio 等 | 推进时钟、触发定时器或完成设备请求 | 在解释器执行期间推进虚拟时间并按事件模型注入中断；具体覆盖见[中断设计](interrupt/v2.md) |

### 内核要遵守的约定
r[core.shims.contracts]

* 页按“分配 → 改用途 → 释放”的顺序使用，与[页状态图](#r-core.page-state)一致：不能重复分配同一页，不能对未分配的页改用途。
* 页接口的参数是页对齐的物理地址和页数；改用途时，slot 大小必须能整除页大小。
* 切换任务时，目标任务必须已经通过 `miri_create_new_thread` 登记。
* 页的生命周期变化时必须调用对应接口。KMiri 只看得到被通知的变化，漏掉一次通知不会当场报错，而是让 KMiri 的记录与内核的实际状态不再一致，导致之后漏报或误报。

### 出错时的三种结果
r[core.shims.errors]

接口被误用或检查不通过时，可能出现三种结果。它们的含义不同，排查方向也不同：

| 结果 | 典型原因 | 应该怀疑谁 |
| --- | --- | --- |
| 报告 UB | 页状态不符，复制涉及非 Untyped 页，访问找不到对象 | 通常是内核的错误，也可能是适配时漏了通知 |
| 中止执行 | 切换到未登记的任务 | 多半是适配代码有误 |
| 解释器 panic | 部分非法参数，或解释器内部记录缺失（如 [KMiri#261](https://github.com/KMiri-rs/KMiri/issues/261)） | 先当作 KMiri 自身的问题排查 |

出现 panic 是因为 KMiri 还没把所有参数检查做成正式的错误报告，一部分仍用断言实现。如何阅读具体的报错，见[检查能力与错误模型](checking-and-error-model.md)。

### 实现
r[core.shims.implementation]

星绽仍声明 `kern_miri_read_u8_untyped` 和 `kern_miri_write_u8_untyped`，但解释器未实现这两个接口。`kern_miri_copy` 已由解释器实现并用于星绽内存复制路径。解释器还实现 IRQ 控制、IRQ source、IPI、MMIO 和端口读写；定时器和设备事件由配置驱动的虚拟时钟与设备模型推进。覆盖范围受已实现的设备种类和配置约束，并非完整模拟真实中断控制器或所有设备。

<details>
<summary>源代码</summary>

* [解释器中的 Shims 分派][src31]
* [星绽中的接口声明][src32]、[`kern_miri_copy` 的调用处][src33]
* [清零中的断言][src34]

</details>

<!-- Permanent source links pinned to the checked-out KMiri and Asterinas commits. -->
[src1]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/physical_mem.rs
[src2]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/physical_mem.rs
[src3]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/physical_mem.rs
[src4]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/shims/foreign_items.rs
[src5]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/physical_mem.rs
[src6]: https://github.com/KMiri-rs/asterinas/blob/f1c77e7827f9c7fe256ce73dea0bed2a1d70a13b/ostd/src/mm/frame/allocator.rs
[src7]: https://github.com/KMiri-rs/asterinas/blob/f1c77e7827f9c7fe256ce73dea0bed2a1d70a13b/ostd/src/mm/heap/slab.rs
[src8]: https://github.com/KMiri-rs/asterinas/blob/f1c77e7827f9c7fe256ce73dea0bed2a1d70a13b/ostd/src/mm/page_table/node/mod.rs
[src9]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/tests/ub-page-state/src/lib.rs
[src10]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/tests/fail/kmiri/physical-copy-uninitialized.rs
[src11]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/tests/pass/kmiri/physical-copy-initialized.rs
[src12]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/page_table.rs
[src13]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/alloc_addresses/mod.rs
[src14]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/shims/foreign_items.rs
[src15]: https://github.com/KMiri-rs/asterinas/blob/f1c77e7827f9c7fe256ce73dea0bed2a1d70a13b/ostd/src/arch/miri/mm/mod.rs
[src16]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/machine.rs
[src17]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/concurrency/scheduler.rs
[src18]: https://github.com/KMiri-rs/asterinas/blob/f1c77e7827f9c7fe256ce73dea0bed2a1d70a13b/ostd/src/arch/miri/mm/mod.rs
[src19]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/alloc_addresses/mod.rs
[src20]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/physical_mem.rs
[src21]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/alloc_addresses/mod.rs
[src22]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/machine.rs
[src23]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/machine.rs
[src24]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/machine.rs
[src25]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/alloc_addresses/mod.rs
[src26]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/shims/foreign_items.rs
[src27]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/concurrency/thread.rs
[src28]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/concurrency/thread.rs
[src29]: https://github.com/KMiri-rs/asterinas/blob/f1c77e7827f9c7fe256ce73dea0bed2a1d70a13b/ostd/src/task/scheduler/mod.rs
[src30]: https://github.com/KMiri-rs/asterinas/blob/f1c77e7827f9c7fe256ce73dea0bed2a1d70a13b/ostd/src/task/processor.rs
[src31]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/shims/foreign_items.rs
[src32]: https://github.com/KMiri-rs/asterinas/blob/f1c77e7827f9c7fe256ce73dea0bed2a1d70a13b/ostd/src/arch/miri/mod.rs
[src33]: https://github.com/KMiri-rs/asterinas/blob/f1c77e7827f9c7fe256ce73dea0bed2a1d70a13b/ostd/src/mm/io/copy.rs
[src34]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/shims/foreign_items.rs
[phys-config]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/config_toml.rs
[toml-config]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/config_toml.rs
[physical-memory]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/physical_mem.rs
[tock-config]: https://github.com/KMiri-rs/tock/blob/74e3a62bcf48eee4d4f7bb95e4f493871e4ed629/boards/qemu_rv64_virt/kmiri.toml
[blueos-config]: https://github.com/KMiri-rs/KMiri/blob/a4373f95939b8f80cb8b73d80a98ffa28b79a3c2/blueos/kmiri.toml
