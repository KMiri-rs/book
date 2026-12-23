# 内核接口

本章讲一个内核怎样接入 KMiri：解释器向内核提供哪些东西，内核为此允许改哪些地方，四个内核各用了什么。每个原语的准确语义、机器描述的写法和报错的读法在[下一章](kernel-interface-semantics.md)。

所有数字和「谁在用」都按这些版本核对：KMiri [313f646][kmiri]，星绽 [82cb9e7][ast]，DragonOS [c8a99a8][dos]，Tock [a90f0ff][tock]，BlueOS [10a3355][bos]。

用到的几个词：

- **原语**：内核里写 `extern "Rust"` 声明、由 KMiri 实现的函数，名字都以 `kern_miri_` 开头。下文省略这个前缀。
- **移植层**：每个内核里把内核接到 KMiri 的那一层代码。星绽叫 `arch/miri`，其余三个叫 `arch/kmiri`，加上各自的板子目录。
- **机器描述**：`kmiri.toml`，写明内存、CPU 数、设备、用户程序等。

## 接口的四个面
r[iface.faces]

| 面 | 是什么 | 内核要不要改代码 |
|---|---|---|
| 机器描述 | `kmiri.toml`：内存图、CPU 数、设备、链接段、内存池、用户程序、中断注入 | 不改 |
| 启动信息表 | 引导程序本该交给内核的东西：CPU 数、内存图、设备、命令行、初始内存盘、控制台寄存器、启动页表的根。跟在入口函数的参数后面（[格式](kernel-interface-semantics.md#r-ifs.boot-info)） | 移植层读它 |
| 访问拦截 | 内核照原样写，KMiri 认出来：volatile 读写落在设备寄存器窗口就交给设备，落在裸页帧就按字节读写；内核的 `memcpy`（`volatile_copy_memory`）按整块拷贝处理 | 不改 |
| 原语 | Rust 写不出来的事，由内核调一个函数告诉 KMiri | 改，位置限定在[移植规范](#r-iface.porting)的三类 |

## 什么才做成原语
r[iface.criteria]

一件事能用前三个面解决，就不做原语。原语只有两类，下面的表里用一个字标：

- **操**（操作）：要机器做一件事。真机上靠特权指令、汇编，或中断控制器、定时器这类平台硬件完成，例如开关中断、切换上下文、设定时器。KMiri 的机器里没有这些硬件，所以由原语来做。
- **声**（声明）：机器不用做事，但含义 MIR 看不出来，要由内核说明。例如分配器交出一块内存，在代码里只是算出一个指针；新建一条执行流，在真机上只是往栈里填几个数。

原语里不出现任何真实处理器的寄存器、指令或中断控制器。同一套原语给 x86-64 目标的内核（星绽、DragonOS）和 RISC-V 目标的内核（Tock、BlueOS）用，语义没有按架构区分的地方。机器里也没有真实平台的设备：没有本地 APIC、IOAPIC、PLIC、CLINT、串口芯片、ACPI 表和 PCI 总线，只有 virtio-mmio 设备。

### 为什么控制台是设备寄存器，中断和定时器却是指令
r[iface.criteria.console]

控制台输出是对一个寄存器的 volatile 写，而设定时器、屏蔽中断线、发核间中断都是指令。

**决定的理由只有一条：它们改不改变接下来执行哪条 MIR。** 定时器、中断线、核间中断是机器自己的状态，决定什么时候打断内核、转去执行处理函数。控制台输出不改变接下来执行什么，也不改变什么是 UB，它只是给人看的，所以不进机器，和别的设备一样放在外面。

为什么不把中断和定时器也做成寄存器？
- 真机上两种做法都有，所以硬件给不出答案。RISC-V 的 CLINT 和旧式 APIC 用内存映射的寄存器；x2APIC、RISC-V 的 `stimecmp`、GICv3 的 CPU 接口用特权寄存器；8259 用 x86 的端口指令，LoongArch 用 `iocsr` 指令。
- 做成寄存器，就要选定某一种中断控制器的布局，接口就不再和平台无关。控制台没有这个问题：它只有一个寄存器，一次写一个字节，没有布局可选。

### 页表为什么由内核自己建
r[iface.criteria.page-table]

页表是有意留的例外：KMiri 用固定的四级、每项 8 字节的格式（[格式](kernel-interface-semantics.md#r-ifs.page-table.format)），内核照常自己建表、改表。建表、释放和冲刷的次序正是要查的对象，做成「映射一页」这样的原语就查不到了。

## 移植规范
r[iface.porting]

一个内核接入 KMiri，只允许下面三类改动：

1. **切换点**：选中移植层的那处 `cfg`；以及把上层内核里碰真实硬件的「如果是 x86-64」改成「x86-64 且不是 KMiri」，走内核给其它架构准备的分支。只改条件，不改代码。
2. **移植层**：用原语实现内核自己的架构接口。里面不出现真实处理器的寄存器、指令、中断控制器，也不复用原生架构目录的源文件。
3. **通知钩子**：插在内核自己的分配器边界，和 DMA 交出、收回的地方。原生构建下是空操作。

另单列一类**测试入口胶水**（怎么枚举测试、怎么打印结果），不许改内核行为。三类之外的改动逐条写理由。

两个工具检查这条规范，不合规就以失败退出：

- [`tool/port-neutral.py`][port-neutral] 查第 2 条：在移植层里找真实寄存器、指令、中断控制器、平台和架构的名字。上层内核强制要求的名字写进[例外表][port-neutral-toml]，每条写理由。
- [`tool/port-audit.py`][port-audit] 查移植层之外：列出每一处 `cfg(miri)` 和类似条件并归类，碰到没有规则覆盖的位置就报出来。

| 内核 | 移植层大小 | 真实硬件的名字 | 例外 | 移植层外的通知钩子 |
|---|---|---|---|---|
| 星绽 | 32 个文件 2,908 行 | 0 | 15 | 15 |
| DragonOS | 43 个文件 5,407 行 | 0 | 24 | 15 |
| Tock | 24 个文件 2,739 行 | 0 | 0 | 4 |
| BlueOS | 6 个文件 704 行 | 0 | 1 | 4 |

星绽在移植层外还有一处直接调原语的地方不是钩子：每 CPU 变量段的整段拷贝，它替换了原生的 `memcpy`（理由见 [`link_section_copy`](kernel-interface-semantics.md#r-ifs.memory.link-section)）。

## 原语总表
r[iface.primitives]

共 35 个。「类」见[上文](#r-iface.criteria)。最后四列是这个原语在各内核里有没有调用：A 星绽，D DragonOS，T Tock，B BlueOS。点原语名看它的语义。

### 时间与中断
r[iface.primitives.irq]

| 原语 | 做什么 | 类 | A | D | T | B |
|---|---|---|---|---|---|---|
| [`time_now`](kernel-interface-semantics.md#r-ifs.time) | 读虚拟时间 | 操 | ● | ● | ● | ● |
| [`timer_set`](kernel-interface-semantics.md#r-ifs.timer) | 设本 CPU 的定时器 | 操 | ● | ● | ● | ● |
| [`ipi_send`](kernel-interface-semantics.md#r-ifs.ipi) | 发核间中断 | 操 | ● | ● |  | ● |
| [`irq_line_set_masked`](kernel-interface-semantics.md#r-ifs.irq-line) | 屏蔽、放开一条线 | 操 | ● | ● | ● |  |
| [`irq_line_ack`](kernel-interface-semantics.md#r-ifs.irq-line) | 应答一条线 | 操 | ● | ● | ● |  |
| [`irq_enable`](kernel-interface-semantics.md#r-ifs.irq-entry) | 开本 CPU 的中断 | 操 | ● | ● | ● | ● |
| [`irq_disable`](kernel-interface-semantics.md#r-ifs.irq-entry) | 关本 CPU 的中断 | 操 | ● | ● | ● | ● |
| [`irq_is_enabled`](kernel-interface-semantics.md#r-ifs.irq-entry) | 问中断开着没有 | 操 | ● | ● | ● | ● |
| [`register_irq_entry`](kernel-interface-semantics.md#r-ifs.irq-entry) | 登记中断入口 | 操 | ● | ● | ● | ● |
| [`wait_for_interrupt`](kernel-interface-semantics.md#r-ifs.wait) | 停机等中断 | 操 | ● | ● | ● | ● |

### CPU 与上下文切换
r[iface.primitives.cpu]

| 原语 | 做什么 | 类 | A | D | T | B |
|---|---|---|---|---|---|---|
| [`current_cpu`](kernel-interface-semantics.md#r-ifs.cpu) | 本 CPU 号 | 操 | ● | ● | ● | ● |
| [`start_cpu`](kernel-interface-semantics.md#r-ifs.cpu) | 启动一个 CPU | 操 | ● | ● |  | ● |
| [`cpu_stop`](kernel-interface-semantics.md#r-ifs.cpu) | 本 CPU 永久停下 | 操 | ● | ● |  |  |
| [`context_create`](kernel-interface-semantics.md#r-ifs.context) | 新建内核执行上下文 | 声 | ● | ● |  | ● |
| [`context_switch`](kernel-interface-semantics.md#r-ifs.context) | 切到另一个上下文 | 操 | ● | ● |  | ● |
| [`jump`](kernel-interface-semantics.md#r-ifs.jump) | 从保存的程序位置继续 | 操 | ● |  |  | ● |

### 关机
r[iface.primitives.boot]

| 原语 | 做什么 | 类 | A | D | T | B |
|---|---|---|---|---|---|---|
| [`power_off`](kernel-interface-semantics.md#r-ifs.power-off) | 关机并给出退出码 | 操 | ● | ● | ● | ● |

### DMA
r[iface.primitives.dma]

| 原语 | 做什么 | 类 | A | D | T | B |
|---|---|---|---|---|---|---|
| [`dma_map`](kernel-interface-semantics.md#r-ifs.dma) | 把内存交给设备 | 声 | ● | ● | ● |  |
| [`dma_unmap`](kernel-interface-semantics.md#r-ifs.dma) | 把内存从设备收回 | 声 | ● | ● | ● |  |

### 内存记账
r[iface.primitives.memory]

| 原语 | 做什么 | 类 | A | D | T | B |
|---|---|---|---|---|---|---|
| [`alloc_pages`](kernel-interface-semantics.md#r-ifs.memory.pages) | 页分配器交出页帧 | 声 | ● | ● |  |  |
| [`dealloc_pages`](kernel-interface-semantics.md#r-ifs.memory.pages) | 页帧归还 | 声 | ● | ● |  |  |
| [`pool_born`](kernel-interface-semantics.md#r-ifs.memory.block) | 这段内存成为一个 Rust 分配（块），页帧可以不连续 | 声 | ● | ● |  |  |
| [`pool_died`](kernel-interface-semantics.md#r-ifs.memory.block) | 块归还，可以只还一部分 | 声 | ● | ● |  |  |
| [`object_born`](kernel-interface-semantics.md#r-ifs.memory.object) | 分配器交出一个对象 | 声 | ● | ● | ● | ● |
| [`object_died`](kernel-interface-semantics.md#r-ifs.memory.object) | 对象归还，布局不符就报错 | 声 | ● | ● | ● | ● |
| [`object_realloc_begin`](kernel-interface-semantics.md#r-ifs.memory.realloc) | 对象开始扩缩 | 声 |  |  |  | ● |
| [`object_realloc_end`](kernel-interface-semantics.md#r-ifs.memory.realloc) | 对象扩缩完成 | 声 |  |  |  | ● |
| [`link_section_copy`](kernel-interface-semantics.md#r-ifs.memory.link-section) | 整段拷贝每 CPU 变量所在的链接段 | 声 | ● |  |  |  |

### 页表与快表
r[iface.primitives.page-table]

| 原语 | 做什么 | 类 | A | D | T | B |
|---|---|---|---|---|---|---|
| [`set_root_page_table`](kernel-interface-semantics.md#r-ifs.page-table.root) | 切换地址空间 | 操 | ● | ● |  |  |
| [`tlb_flush_addr`](kernel-interface-semantics.md#r-ifs.page-table.tlb) | 冲刷快表里的一页 | 操 | ● | ● |  |  |
| [`tlb_flush_all`](kernel-interface-semantics.md#r-ifs.page-table.tlb) | 冲刷整个快表 | 操 | ● | ● |  |  |

### 整块拷贝与可缺页访问
r[iface.primitives.bulk]

| 原语 | 做什么 | 类 | A | D | T | B |
|---|---|---|---|---|---|---|
| [`copy`](kernel-interface-semantics.md#r-ifs.bulk) | 整块拷贝，可缺页 | 操 | ● | ● |  |  |
| [`atomic_load_u32`](kernel-interface-semantics.md#r-ifs.bulk) | 原子读，可缺页 | 操 | ● | ● |  |  |
| [`atomic_cmpxchg_u32`](kernel-interface-semantics.md#r-ifs.bulk) | 原子比较交换，可缺页 | 操 | ● | ● |  |  |

### 用户程序
r[iface.primitives.user]

| 原语 | 做什么 | 类 | A | D | T | B |
|---|---|---|---|---|---|---|
| [`user_step`](kernel-interface-semantics.md#r-ifs.user) | 进用户态，直到它下次需要内核 | 操 | ● | ● | ● |  |

### 各内核共用的情况
r[iface.primitives.sharing]

- 星绽用 33 个，DragonOS 31 个，BlueOS 18 个，Tock 16 个。每个原语至少有一个内核在用。
- 四个内核都用的 11 个：`time_now`、`timer_set`、`irq_enable`、`irq_disable`、`irq_is_enabled`、`register_irq_entry`、`wait_for_interrupt`、`current_cpu`、`power_off`、`object_born`、`object_died`。两个或三个内核用的 21 个。
- 没有的特性就不用对应的原语。Tock 和 BlueOS 没有页表和页帧分配器，板子信息是编译时常量；Tock 单核，内核没有多条执行流；BlueOS 的 KMiri 板没有用户态，也没有设备。
- 只有一个内核用的 3 个：

| 原语 | 内核 | 为什么只有它 |
|---|---|---|
| `object_realloc_begin` `object_realloc_end` | BlueOS | 只有它的分配器自带原地扩缩 |
| `link_section_copy` | 星绽 | 只有它把一个链接段整段拷给每个从核。不能换成一次 `memcpy`：副本里每个变量到哪里为止，只有链接器知道 |

<details>
<summary>源代码</summary>

- 原语的入口都在解释器的 `foreign_items.rs`，按组：[时间、定时器、核间中断和设备中断线][fi-time]、[关机][fi-output]、[中断总开关、停机和入口][fi-irq]、[用户程序][fi-user]、[CPU][fi-cpu]、[`jump`][fi-jump]、[上下文][fi-context]、[页帧][fi-pages]、[对象][fi-object]、[块][fi-pool]、[DMA][fi-dma]、[扩缩][fi-realloc]、[页表根与快表][fi-pt]、[链接段拷贝][fi-link-copy]、[整块操作][fi-bulk]。
- 不经过原语的：[启动信息表][fi-boot]、[控制台寄存器][console-rs]。
- 背后的实现：[块与对象][kernel-object]、[设备访问内存][dma-rs]、[中断源与设备中断线][irq-rs]、[用户程序][user-rs]、[机器描述][config]。
- 各内核声明和调用原语的地方：[星绽][ast-arch]、[DragonOS][dos-arch]、[Tock][tock-arch]、[BlueOS][bos-arch] 和它的[分配器通知][bos-notify]。

</details>

[kmiri]: https://github.com/KMiri-rs/KMiri/tree/313f646461c6d992e05143a452096a3745f275af
[ast]: https://github.com/KMiri-rs/asterinas/tree/82cb9e795c6ebeb435c77d410a6896067de7afe4
[dos]: https://github.com/KMiri-rs/DragonOS/tree/c8a99a8672de257f62671ee0f855b8ff2e4faeed
[tock]: https://github.com/KMiri-rs/tock/tree/a90f0ff04f4e991c08ce1ff6c2061712cb2c5066
[bos]: https://github.com/KMiri-rs/vivoblueos-kernel/tree/10a3355f1cb95420062996fab0cd151eab557e89
[port-neutral]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/tool/port-neutral.py
[port-neutral-toml]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/tool/port-neutral.toml
[port-audit]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/tool/port-audit.py
[fi-time]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1021-L1063
[fi-output]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1064-L1079
[fi-irq]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1080-L1168
[fi-boot]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/boot_info.rs
[console-rs]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/bus.rs
[fi-user]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1169-L1177
[fi-cpu]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1178-L1213
[fi-jump]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1214-L1282
[fi-context]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1283-L1343
[fi-pages]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1344-L1370
[fi-object]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1371-L1388
[fi-pool]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1389-L1405
[fi-dma]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1406-L1424
[fi-realloc]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1425-L1440
[fi-pt]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1441-L1459
[fi-link-copy]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1460-L1476
[fi-bulk]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/foreign_items.rs#L1477-L1545
[kernel-object]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/alloc_addresses/kernel_object.rs
[dma-rs]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/dma.rs
[irq-rs]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/irq.rs
[user-rs]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/kmiri_user.rs
[config]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/config_toml.rs
[ast-arch]: https://github.com/KMiri-rs/asterinas/tree/82cb9e795c6ebeb435c77d410a6896067de7afe4/ostd/src/arch/miri
[dos-arch]: https://github.com/KMiri-rs/DragonOS/blob/c8a99a8672de257f62671ee0f855b8ff2e4faeed/kernel/src/arch/kmiri/primitives.rs
[tock-arch]: https://github.com/KMiri-rs/tock/blob/a90f0ff04f4e991c08ce1ff6c2061712cb2c5066/arch/kmiri/src/machine.rs
[bos-arch]: https://github.com/KMiri-rs/vivoblueos-kernel/blob/10a3355f1cb95420062996fab0cd151eab557e89/kernel/kernel/src/arch/kmiri/mod.rs
[bos-notify]: https://github.com/KMiri-rs/vivoblueos-kernel/blob/10a3355f1cb95420062996fab0cd151eab557e89/kernel/kernel/src/allocator/notify.rs
