# 核心设计

本章说明 KMiri 怎样让 Miri 理解内核管理的内存和执行过程。Miri 解释执行 Rust MIR，检查执行路径上的未定义行为；它原本面向普通用户态程序（见[引言](intro.md#r-intro.background)），并不自带物理内存、MMU、内核线程或设备模型。KMiri 通过 Mirch 伪架构、地址/对象映射以及一组内核接口补上这些语义。

实现现状以 KMiri commit [`313f646`][kmiri] 为准，四个内核的提交号见[内核接口](core-design/kernel-interface.md)。四个内核用到的机制不一样多：星绽和 DragonOS 开页表、有页帧层、能跑多核；Tock 和 BlueOS 的配置关掉页表（`page_table = false`），没有页帧层，分配器管理的内存由机器描述里的 `[[pool]]` 给出，BlueOS 配两个 CPU，Tock 单核。下文说明的是模型提供的语义，不等于完整硬件仿真。

要从用户程序发起系统调用并追踪内核返回后的分支，可先读[解释执行内核的原生用户态测试](core-design/kernel-userspace.md)。该章单独标注 Redox 适配所用的解释器和系统库版本。

## 设计思路：Mirch 伪 CPU 架构
r[core.approach]

普通 Miri 跑不了内核，根本原因是内核要直接操作硬件：建立页表，在指定的物理页上存放数据，自己切换线程的栈。在真实机器上，这些事情靠汇编和 CPU 完成；Miri 不能解释汇编，也没有“物理内存”“页表”“CPU”这些概念。

Rust 内核本来就要支持多种 CPU 架构，通常把与硬件相关的代码集中在架构层（如 `arch/x86`、`arch/riscv`）。KMiri 利用了这一点：它定义了一种只存在于解释器中的伪架构 **Mirch**，内核像移植到新架构一样，为 Mirch 写一个架构层。与真实架构不同，这个架构层完全用 Rust 编写，原本要靠汇编完成的硬件操作，改为调用 KMiri 提供的[原语](#r-core.primitives)。Mirch 是一种独立的架构，不是哪种真实处理器的简化版：接口里没有真实处理器的寄存器、指令和中断控制器，机器里也没有真实平台的设备芯片，四个内核用的是同一套接口、同一种机器。

![内核在真实硬件上与在 KMiri 中运行的分层对照](images/core-layers.svg)

这样一来，架构层以外的内核代码（内存管理、页表管理、调度器等）尽量保持原样，并在 Miri 中解释执行。需要替换的是整个架构层；架构层以外只插钩子，和改几处编译条件。四个内核按同一条[移植规范](core-design/kernel-interface.md#r-iface.porting)接入：一处切换点选中这个架构层（星绽叫 `arch/miri`，其余三个叫 `arch/kmiri`），架构层用 KMiri 的原语实现内核自己的 arch 接口，再在分配器边界和 DMA 交出、收回处插钩子。各内核的适配进度见[适配路线图](overview.md#r-overview.kernel.roadmap)。

Mirch 需要替代真实硬件提供几项能力，下表也是本章其余各节的顺序：

| 内核要做的事 | 普通 Miri 缺什么 | KMiri 的设计 |
| --- | --- | --- |
| 按物理地址管理内存 | 对象地址由解释器随意分配，没有“物理内存” | [伪物理内存](#r-core.memory)：预留一块内存作为物理内存 |
| 分配页、决定页的用途、回收页 | 不知道一页现在能不能用、用来存什么 | [页状态跟踪](#r-core.page-state)：为每个页帧记录状态，由内核通知变化 |
| 用页表把虚拟地址映射到物理地址 | 只有一种地址，没有翻译这一步 | [页表模型](#r-core.page-table)：按内核设置的页表翻译地址 |
| 在自己管理的内存上创建对象 | 对象只能由 Rust 运行时创建 | [地址感知的分配](#r-core.allocation)：把内核交出的块和对象变成落在指定地址的 Miri 分配 |
| 响应中断，使用定时器和设备 | 没有内核中断、虚拟时间或设备寄存器 | 抽象的定时器、核间中断和设备中断线，虚拟时钟，virtio-mmio 设备；详见[中断模拟](core-design/kernel-interrupts.md)、[定时器与设备事件](core-design/kernel-timers-events.md)、[MMIO 与 DMA](core-design/kernel-mmio-dma.md)及 [VirtIO 设备](core-design/kernel-virtio.md) |
| 创建线程并在线程间切换 | 只认识 pthread 这类用户态接口 | [内核线程模型](#r-core.thread)：内核通知创建与切换 |
| 在多个 CPU 上运行、使用 CPU-local 数据 | 没有 CPU 的概念 | [SMP 与 CPU-Local](#r-core.smp)：模拟多个 CPU |

内核调用的全部接口、各内核实际用到哪些、移植时允许改动的范围，见[内核接口](core-design/kernel-interface.md)。

这些设计合在一起，决定了内核用一个地址访问内存时会发生什么。有页表的配置中，KMiri 先按执行这次访问的 CPU 的根页表把虚拟地址翻译为物理地址，配置了 `[tlb]` 时先查这个 CPU 的快表；无页表配置按身份地址处理。之后按物理地址找到所在的 Miri 分配：内核交出的对象或块、`[[kalloc]]` 区域、`[[pool]]`，或者解释器自己的对象（栈变量、static、启动页表）。找到分配后，访问照常接受 Miri 的全部检查。没分配的页帧、非 RAM 区域、已释放的对象和设备窗口各走不同的诊断路径。普通访问查不到映射时报成悬空访问，不模拟成缺页异常交给内核；带非空 `fault` 参数的整块操作与原子操作可把缺页交回内核，用户程序的访问也有独立的缺页路径（见[整块拷贝与可缺页访问](core-design/kernel-interface-semantics.md#r-ifs.bulk)和[用户程序](core-design/kernel-interface-semantics.md#r-ifs.user)）。根页表、页帧状态和对象生命周期由内核及配置提供。

## 伪物理内存
r[core.memory]

### 设计
r[core.memory.design]

在普通 Miri 中，栈变量、static 和堆对象都是解释器内部的对象（`Allocation`）。它们的地址由 Miri 分配，只保证彼此不重叠，因为用户态程序不关心对象具体在哪个地址。内核则不同：它把内存看作一段按物理地址编号的页，自己决定哪一页放页表、哪一页给 slab 分配器，并且直接拿地址访问。地址没有真实含义，内核的这些操作就无从执行。

所以 KMiri 在解释器里预留一块连续 backing，作为内核看到的伪物理内存，物理地址就是这块 backing 的偏移。memory map 还会标出可用 RAM 与 reserved/non-RAM 区域。整体可理解为两个主要区域（下图右侧）：

* **内核代码区**：容纳启动页表、内核 static、CPU-local 段及解释器分配的线程栈等解释器对象，并映射到配置的内核虚拟地址范围。
* **物理地址 backing**：保存页分配器管理的页、固定地址 `[[kalloc]]` 区域和 `[[pool]]` allocator 区域；其中 reserved/non-RAM 范围由 memory map 标出。

![普通 Miri 与 KMiri 的内存与地址对比](images/core-memory.svg)

KMiri 主要扩展对象地址解析与创建来源：对象可以落在伪物理内存的指定地址；内核通过内存记账原语说明页帧、块和对象什么时候开始、什么时候结束。Miri 仍负责对象内存访问的初始化、边界、provenance、借用和数据竞争检查。

`total_mem_size` 指定物理地址上限。`cpu_local_size` 改变 CPU-local 段及内核代码区的大小。启用分页时，`kernel_code_in_linear_map` 可将镜像从默认内核基址切换到线性映射基址。这两个基址由 `PhysConfig` 定义。

### 实现
r[core.memory.implementation]

页大小固定为 4 KiB。配置可开启或关闭页表：启用时页帧状态由 memory map 初始化，可用 RAM 页为 `Unused`，reserved/空洞为 `NonRam`；关闭时按身份地址处理，不建立逐页状态表，因此没有页帧状态检查。`[[kalloc]]` 描述固定地址区域，可预载文件内容；`[[pool]]` 描述内核分配器管理的一段内存，KMiri 把它作为一个块，收到对象通知时在块里建立对象。Tock 和 BlueOS 都用 `[[pool]]` 给出分配器管理的内存，用 `[[kalloc]]` 给出固定地址的区域。

<details>
<summary>源代码</summary>

[物理内存配置][phys-config]、[KMiri 配置字段][toml-config]、[内存 backing 与 memory map][physical-memory]、[Tock 板配置][tock-config]、[BlueOS 配置][blueos-config]

</details>

## 页状态跟踪
r[core.page-state]

### 设计
r[core.page-state.design]

真实硬件不关心一页内存是否已经分配、用来做什么，只要地址有效就允许读写。而内核中很多环境级 UB 恰恰出在这里：使用已经释放的页，把同一页同时当作两种东西用，或者把还没准备好的页当成 Rust 对象。所以 KMiri 给每个页帧附加一个真实硬件上没有的状态，并要求内核在页帧易手时告诉解释器。

* **Unused**：未分配。
* **Untyped**：页分配器已经交出（`kern_miri_alloc_pages`），但还不是 Rust 分配，是一块裸内存。内核只能用 volatile 读写和整块内存操作原语碰它，不能在上面建引用。
* **Typed**：页帧属于一个 Miri 分配。用途由 `TypedKind` 标识，只有三种：`Pool`（内核用 `kern_miri_pool_born` 把这段页帧变成一个块）、`PageTable`（解释器替内核建的启动页表）、`CpuLocalCopy`（`kern_miri_link_section_copy` 拷出来的 CPU-local 段副本）。
* **NonRam**：不属于可用 RAM 的洞或保留区域；不会被 KMiri 当作可分配 backing。

内核这一侧的状态转换：

```
Unused --alloc_pages--> Untyped（裸内存） --pool_born--> Typed（块）
   ^                       |    ^                         |
   +-----dealloc_pages-----+    +---------pool_died-------+
   +-----------------------dealloc_pages------------------+
```

状态对不上时（例如对没分配的页帧 `pool_born`、重复分配同一页帧、块和活着的块重叠），报 `machine rule violation (frame)`，报告给出地址；页帧状态不符时，还给出页号、期望的状态和实际的状态。

有了页帧状态，整页的释放后使用也能被发现：页帧回收时，上面的块和对象随之结束，之后再用旧地址访问就找不到分配。

块和对象这两层、各内核怎样用这三层，见[内存三层模型](core-design/kernel-interface-semantics.md#r-ifs.memory.layers)。

### 实现
r[core.page-state.implementation]

* 星绽和 DragonOS 开页表，有页帧层：星绽在页分配器交出页帧时调 `alloc_pages`，slab 页、页表页、页帧元数据数组、CPU-local 存储和内核栈再 `pool_born` 成块；DragonOS 原生不区分有类型和无类型页帧，`alloc_pages` 之后立刻 `pool_born`。Tock 和 BlueOS 关页表，没有页帧层。覆盖范围取决于移植层是否在每条分配和回收路径上发出通知；漏通知会让页帧状态与内核实际状态失去同步。
* 裸页帧上的整块操作（`kern_miri_copy`）连同「哪些字节已初始化」一起处理，不会因为一次复制就把未初始化的数据当成已初始化；带指针来源的字节不能写进裸页帧，遇到时报不支持。
* `pool_born` 落在裸页帧上时，块继承页帧原有的字节和初始化状态。

<details>
<summary>源代码</summary>

* [页帧状态定义与检查][physical-memory]、[页帧分配 / 回收入口][fi-pages]、[块][fi-pool]、[块和对象的生命周期][kernel-object]、[整块内存操作][fi-bulk]
* 星绽调用：[页帧分配][ast-frame-alloc]、[slab 页成块][ast-slab]
* 测试：[对没分配的页帧建块][t-pool-unalloc]、[从裸页帧复制未初始化数据][t-copy-uninit]

</details>

## 页表模型
r[core.page-table]

### 设计
r[core.page-table.design]

内核用页表决定一个虚拟地址对应哪个物理地址：同一个物理页可以有多个虚拟地址，映射也会随时改变。普通 Miri 只有一种地址，没有翻译这一步。如果 KMiri 不模拟页表，内核把页映射错了，或者映射到了不该映射的页，解释器都察觉不到。

**页表格式。** KMiri 自己定了一种页表格式：4 级，每项 8 字节，页大小 4 KiB，第 3、2 级可以是大页，各位的含义见[格式](core-design/kernel-interface-semantics.md#r-ifs.page-table.format)。两种编译目标都用这一种。位的位置和 x86-64 相同，内核通用部分的页表代码（建表、释放、冲刷次序）不用改，移植层只提供这种格式的表项类型。创建页表页、填写页表项的代码都作为普通 Rust 代码被解释执行，并接受检查。

**根页表。** 真实 CPU 用一个寄存器保存当前页表的根地址。每个 CPU 各有一个根：内核切换页表时调用 `kern_miri_set_root_page_table`，设置的是执行这次调用的 CPU 的根；当前是哪个根，由移植层自己记。从核启动时继承启动它的 CPU 的根。

**启动页表。** 内核启动初期通常用汇编建一张临时页表，之后才进入 Rust 代码。KMiri 无法执行这段汇编，所以在开始解释前替内核建好一张启动页表：映射内核代码区，并提供一段线性映射供早期初始化使用。之后内核建立并切换到自己的完整页表。

**地址翻译。** 内核把一个整数地址当作指针使用时（例如由物理地址换算出虚拟地址再访问），KMiri 按执行这次访问的 CPU 的根页表逐级查找，得到物理地址，再进入页帧状态和分配的查找。

**快表。** 真实 CPU 会缓存地址翻译结果，内核改了映射后要在每个可能缓存过的 CPU 上冲刷。机器描述里写了 `[tlb]` 时，每个 CPU 有自己的快表：按页表规则翻译出来的内核地址会缓存下来，直到内核调用 `kern_miri_tlb_flush_addr` 或 `kern_miri_tlb_flush_all` 冲掉。经过一个页表已经不再支持的旧表项访问，和硬件一样落到旧页帧上；旧页帧在缓存之后被回收的，报 `machine rule violation (translation)`（那块内存已经或随时会归别人），否则报一次警告。

### 实现
r[core.page-table.implementation]

页表模型负责地址翻译，不是完整 MMU 仿真。当前边界如下：

* **权限检查只在会缺页的访问上做。** 带非空 `fault` 参数的整块内存操作按硬件规则翻译：每一级表项都要在场，写访问还要每一级可写。用户程序的访问还要每一级都允许用户态访问，不允许的访问就是缺页，交回内核处理。内核的普通访问只看在场位和大页位，通过只读映射写入不报错。
* **翻译失败。** 页表查不到映射时，只对内核代码区和启动页表的线性映射尝试回退；其它地址保持未解析，通常会以悬空访问报错。普通访问不会变成缺页异常交给内核。
* **映射一致性检查没有做。** 设计目标是在内核修改页表后，检查是否出现了不该有的映射，例如同一个内核对象有两个内核虚拟地址。KMiri 能察觉启动页表的页被写入，但写入后的检查还是空的。
* **快表的简化。** CPU 不会自己丢弃缓存的表项（硬件可能随时丢，那只会藏住旧表项的使用）；只缓存按页表规则翻译出来的表项，启动页表不缓存；设置根页表不冲刷任何表项，冲刷由移植层照它的架构来做；用户程序的访问直接对照页表检查，不经快表。

<details>
<summary>源代码</summary>

* [启动页表与地址翻译][page-table]、[快表][tlb]、[翻译失败时的回退][physical-memory]
* [根页表与冲刷快表][fi-pt] → [星绽调用][ast-mm]
* 测试：[经旧表项访问已回收的页帧][t-tlb-freed]、[经旧表项访问（警告）][t-tlb-stale]、[每个 CPU 一个快表][t-tlb-per-cpu]

</details>

## 地址感知的分配
r[core.allocation]

### 设计
r[core.allocation.design]

有了伪物理内存，就必须保证 Miri 中的每个对象都确实“住”在这块内存里，对象的字节就是伪物理内存对应位置的字节。否则会出现两份数据。例如内核用 `ptr::copy` 按地址把栈上的数组复制到某个页，如果这个数组的字节实际存在 Miri 自己的存储里，伪物理内存中那个地址就是空的，复制结果就是错的。

对象有两个来源，处理方式不同：

**内核在自己管理的内存上创建的对象。** 内核分配器交出一段内存时，移植层在分配器边界告诉 KMiri：`kern_miri_pool_born` 把一段内存变成一个块，`kern_miri_object_born` 在块里（或直接在裸页帧上、从页边界起）登记一个对象。KMiri 在那个地址建立一个同样大小的 Miri 分配，块和对象的边界就是 Miri 检查越界、释放后使用和二次释放的边界。归还时内核调 `pool_died` 或 `object_died`，对应的分配随之结束。由 KMiri 按需建立的只有两种：启动页表的页，和 CPU-local 段副本里的变量，都是第一次经地址访问到时才建立分配。

**Rust 运行时创建的对象，即栈变量和 static。** 它们仍由 Miri 按原有方式创建，KMiri 在它们第一次需要具体地址时，把它们搬到内核代码区中的对应位置。搬的不只是字节，还有“哪些字节已初始化”和“字节中的指针来自哪个对象”这两类信息，这样 Miri 之后的检查结果不受影响。

**栈空间回收。** 内核代码区大小有限。普通 Miri 不关心栈变量的地址会不会被重复使用，但在 KMiri 中，如果函数返回后不回收它用过的栈地址，地址很快就会耗尽。所以 KMiri 为每个线程记录栈地址用到了哪里：调用函数时记下当前位置，函数返回或展开时恢复，同时删除该函数的栈对象。

### 实现
r[core.allocation.implementation]

* 四个内核都调 `object_born`。块的来源不同：星绽和 DragonOS 在页帧上 `pool_born`，Tock 和 BlueOS 用机器描述里的 `[[pool]]`。
* 块整块是一个分配，对象的边界靠 `object_born` 划。带来源的指针照样被对象边界管住；用整数地址（不带来源）从一个对象越过它的末尾、但还落在同一块里的访问，会算到块头上，不报。见[内核内存分配建模](core-design/kernel-allocation.md)。

<details>
<summary>源代码</summary>

* [块和对象][kernel-object]、[对象原语][fi-object]、[在指定地址建立分配、栈对象和 static 搬迁][alloc-addresses]
* [调用时记录栈位置、返回时恢复][machine]

</details>

## 内核线程模型
r[core.thread]

### 设计
r[core.thread.design]

普通 Miri 也支持多线程，但线程是通过模拟 pthread 这类操作系统接口创建的。内核没有这些接口，因为它自己就是实现线程的一方：自己分配栈、保存上下文，由调度器决定下一个运行哪个任务。其中上下文切换通常用汇编写成，Miri 无法执行。

KMiri 让内核在两个时刻通知解释器，调度决策仍然完全由内核做出：

* **创建任务时**，内核调用 `kern_miri_context_create(func, arg, stack_end, stack_size)`，代替原生在新栈上摆好首次切换要弹出的寄存器帧。KMiri 新建一个 Miri 线程，记下它的栈范围，返回线程号；内核把线程号存在任务保存上下文的地方，首次切入时线程从 `func(arg)` 开始。
* **调度器决定切换时**，内核调用 `kern_miri_context_switch(id)`，代替原来的汇编上下文切换。KMiri 把这个 CPU 上正在执行的线程换成目标线程。

由于调度决策来自内核自己的调度器，调度器代码本身也被解释执行、接受检查，KMiri 也不必为每个内核各写一套调度逻辑。

**结束。** 没有「结束上下文」的原语：内核回收一段内存（`dealloc_pages`、`pool_died`、`object_died`）时，栈在这段内存里的线程随之结束，它的栈帧不再运行，局部变量被释放。这和原生一致：任务退出后，它的栈被回收，上下文就不存在了。正在某个 CPU 上运行的线程的栈被回收，报错；切回一个栈已被回收的线程，报 UB。

**栈。** 每个线程有独立的栈地址范围，由内核给出。函数的局部变量仍由 Miri 按 MIR 创建，只是地址落在该线程的栈范围内（回收方式见[栈空间回收](#r-core.allocation)）。KMiri 不模拟汇编层面的栈帧布局。

### 实现
r[core.thread.implementation]

星绽、DragonOS、BlueOS 都在各自的架构层里用这两个原语实现任务切换，任务退出都靠栈内存被回收。Tock 没有内核线程，不用这组原语。任务调度策略和任务生命周期仍由内核控制，KMiri 不替内核实现调度器。

<details>
<summary>源代码</summary>

* [创建 / 切换线程][fi-context]、[栈内存回收时结束线程][kernel-object]、[线程表][thread]
* 星绽调用：[创建与切换][ast-task]
* 测试：[创建与切换][t-context]、[切回栈已回收的线程][t-switch-freed]

</details>

## SMP 与 CPU-Local
r[core.smp]

### 设计
r[core.smp.design]

KMiri 模拟多个 CPU，有两个原因：一是内核本身有大量多核相关的逻辑和 CPU-local 数据，没有 CPU 就运行不起来；二是多个 CPU 交错执行，是让数据竞争等并发错误暴露出来的主要途径。

**怎样产生并发的执行顺序。** 每个 CPU 同时绑定一个活动线程；同一 CPU 上的线程由内核调度器切换。KMiri 在每个 MIR 基本块结束处，以 `[smp].switch_rate`（默认 0.01）的概率选择另一个可运行 CPU 继续执行；只有一个 CPU 在跑时不抽签。执行由单个 Miri 引擎串行推进，这种调度是可复现的随机采样，不是真实并行，也不穷举所有交错。Miri 的数据竞争检查可在实际探索到的交错中发现竞争。

![普通 Miri 与 KMiri 的线程调度模型](images/core-smp.svg)

CPU 间的随机切换由配置项 `[smp].seed` 决定。固定内核版本、配置和 seed，就能复现同一条执行路径。要在某个确定的位置切走，可以在配置里写 `[[smp.switch]]`：指定函数、基本块和语句，执行到那里时换另一个 CPU 接着跑，和 `switch_rate` 互不影响；`switch_rate` 可以设成 0，只在这些点（以及程序自己的自旋提示）切换。

**启动其他 CPU。** 真实内核由主 CPU 通过特定的硬件机制唤醒其他 CPU。在 Mirch 下，内核调用 `kern_miri_start_cpu`，指定 CPU 编号、入口函数、参数和栈，KMiri 为该 CPU 创建第一个线程；从核启动时中断关着，继承页表根。

**CPU-local 数据。** 内核通常把 CPU-local 变量放进 `.cpu_local` 段，每个 CPU 一份副本，段的位置在链接时才确定。而 Miri 在链接之前就开始解释执行，不知道这个段在哪里。所以 KMiri 在内核代码区中预留了一块 CPU-local 区域（大小由 `cpu_local_size` 配置），遇到要放进 `.cpu_local` 段的 static，就把它放在这块区域。原生可以一次 `memcpy` 把整个段拷给从核，但在 Miri 里段中每个 static 是一个独立分配，一次拷贝不能跨分配，所以由 `kern_miri_link_section_copy` 整段拷贝，副本里每个变量各是一个分配。真实架构用一个寄存器保存当前 CPU 的 CPU-local 基地址，KMiri 不设这样的寄存器：内核用 `kern_miri_current_cpu` 问出自己在哪个 CPU 上，拿这个号作下标，从一个静态数组里取基地址。

### 实现
r[core.smp.implementation]

星绽、DragonOS 和 BlueOS 能跑多核，Tock 单核。只有星绽把 `.cpu_local` 段整段拷给每个从核，所以只有它用 `link_section_copy`。设计、检测结果和局限见[多核并发检测的整体设计与进展](smp/design.md)。

<details>
<summary>源代码</summary>

* [基本块末尾随机切换 CPU][thread]、[固定切换点的配置][config-toml]、[启动从核与当前 CPU 号][fi-cpu]、[CPU-local 区域][alloc-addresses]、[整段拷贝][fi-link-copy]
* 星绽调用：[启动从核][ast-smp]、[拷贝 CPU-local 段][ast-cpu-local]、[每 CPU 的基地址][ast-base]
* 测试：[固定切换点][t-switch-point]、[CPU-local 变量的数据竞争][t-cpu-local-race]

</details>

## 原语
r[core.primitives]

前面各节中，内核在关键时刻告诉 KMiri 发生了什么，靠的都是原语。原语是一组由解释器直接实现的函数，共 35 个，名字都以 `kern_miri_` 开头：内核像调用普通 `extern` 函数一样调用它们，KMiri 不去解释函数体，而是更新自己的状态。

需要内核主动通知，是因为这些信息不在 Rust 代码的语义里：一页分给了谁、现在用来存什么、当前的根页表是哪张、下一个运行哪个任务。在真实机器上，它们要么只存在于内核自己的数据结构中，要么由汇编写进 CPU 寄存器，解释器无从推断。KMiri 尽量只对这类事件要求通知，其余逻辑仍由内核原有代码完成（见[设计目标与原则](goals-and-principles.md)）。

除了原语，接口还有三个面：机器描述 `kmiri.toml`，启动时交给内核的启动信息表，和 KMiri 对设备寄存器读写、整块拷贝的识别。接口的全集、各内核实际用到哪些、移植时允许改动的范围，见[内核接口](core-design/kernel-interface.md)；每个原语的准确语义见[下一章](core-design/kernel-interface-semantics.md)。

<!-- Permanent source links pinned to KMiri 313f646 and the kernel commits of the kernel-interface chapter. -->
[kmiri]: https://github.com/KMiri-rs/KMiri/tree/313f646461c6d992e05143a452096a3745f275af
[phys-config]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/config.rs
[toml-config]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/config_toml.rs
[config-toml]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/config_toml.rs
[physical-memory]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/physical_mem.rs
[page-table]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/page_table.rs
[tlb]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/tlb.rs
[kernel-object]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/alloc_addresses/kernel_object.rs
[alloc-addresses]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/alloc_addresses/mod.rs
[machine]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/machine.rs
[thread]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/concurrency/thread.rs
[fi-context]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1283-L1343
[fi-pages]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1344-L1370
[fi-object]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1371-L1388
[fi-pool]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1389-L1405
[fi-pt]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1441-L1459
[fi-link-copy]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1460-L1476
[fi-bulk]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1477-L1545
[t-pool-unalloc]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/fail/kmiri/pool-born-unallocated-page.rs
[t-copy-uninit]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/fail/kmiri/kernel-copy-uninit-from-untyped.rs
[t-tlb-freed]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/fail/kmiri/tlb-stale-freed-frame.rs
[t-tlb-stale]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/pass/kmiri/tlb-stale-entry.rs
[t-tlb-per-cpu]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/pass/kmiri/smp-tlb-per-cpu.rs
[t-context]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/pass/kmiri/context-create-switch.rs
[t-switch-freed]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/fail/kmiri/switch-to-thread-with-freed-stack.rs
[t-switch-point]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/pass/kmiri/smp-switch-point-every.rs
[t-cpu-local-race]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/fail/kmiri/smp-cpu-local-race.rs
[ast-frame-alloc]: https://github.com/KMiri-rs/asterinas/blob/82cb9e795c6ebeb435c77d410a6896067de7afe4/ostd/src/mm/frame/allocator.rs#L335
[ast-slab]: https://github.com/KMiri-rs/asterinas/blob/82cb9e795c6ebeb435c77d410a6896067de7afe4/ostd/src/mm/heap/slab.rs#L111
[ast-mm]: https://github.com/KMiri-rs/asterinas/blob/82cb9e795c6ebeb435c77d410a6896067de7afe4/ostd/src/arch/miri/mm/mod.rs
[ast-task]: https://github.com/KMiri-rs/asterinas/blob/82cb9e795c6ebeb435c77d410a6896067de7afe4/ostd/src/arch/miri/task/mod.rs#L131-L163
[ast-smp]: https://github.com/KMiri-rs/asterinas/blob/82cb9e795c6ebeb435c77d410a6896067de7afe4/ostd/src/arch/miri/boot/smp.rs#L57
[ast-cpu-local]: https://github.com/KMiri-rs/asterinas/blob/82cb9e795c6ebeb435c77d410a6896067de7afe4/ostd/src/cpu/local/mod.rs#L260
[tock-config]: https://github.com/KMiri-rs/tock/blob/a90f0ff04f4e991c08ce1ff6c2061712cb2c5066/boards/configurations/kmiri/kmiri-test-ci/kmiri.toml
[blueos-config]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/blueos/kmiri.toml
[fi-cpu]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1178-L1213
[ast-base]: https://github.com/KMiri-rs/asterinas/blob/82cb9e795c6ebeb435c77d410a6896067de7afe4/ostd/src/arch/miri/cpu/local.rs
