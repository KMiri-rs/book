# 内核接口

本章讲一个内核怎样接入 KMiri：解释器向内核提供哪些东西，内核为此允许改哪些地方，四个内核各用了什么。每个原语的准确语义、机器描述的写法和报错的读法在[下一章](kernel-interface-semantics.md)。

所有数字和「谁在用」都按这些版本核对：KMiri [5bbf41b][kmiri]，星绽 [f4822c5][ast]，DragonOS [1523473][dos]，Tock [3f97e5a][tock]，BlueOS [4127846][bos]。

用到的几个词：

- **原语**：内核里写 `extern "Rust"` 声明、由 KMiri 实现的函数，名字都以 `kern_miri_` 开头。下文省略这个前缀。
- **移植层**：每个内核里把内核接到 KMiri 的那一层代码。星绽叫 `arch/miri`，其余三个叫 `arch/kmiri`，加上各自的板子目录。
- **机器描述**：`kmiri.toml`，写明内存、CPU 数、设备、用户程序等。

## 接口的三个面
r[iface.faces]

| 面 | 是什么 | 内核要不要改代码 |
|---|---|---|
| 机器描述 | `kmiri.toml`：内存图、CPU 数、设备、链接段、内存池、用户程序、中断注入 | 不改 |
| 访问拦截 | 内核照原样写，KMiri 认出来：volatile 读写落在设备寄存器窗口就交给设备，落在裸页帧就按字节读写；内核的 `memcpy`（`volatile_copy_memory`）按整块拷贝处理 | 不改 |
| 原语 | Rust 写不出来的事，由内核调一个函数告诉 KMiri | 改，位置限定在[移植规范](#r-iface.porting)的三类 |

## 什么才做成原语
r[iface.criteria]

一件事能用前两个面解决，就不做原语。做成原语的只有三类理由，下面的表里用一个字标：

- **替**：原生靠特权指令、汇编、中断控制器或定时器芯片完成的事，例如开关中断、切换上下文、设定时器。
- **记**：KMiri 从代码里看不出来的事件，例如分配器交出一块内存、驱动把一段内存交给设备。原生构建下这类调用是空操作。
- **引**：原生由引导程序交给内核的信息，例如内存图、命令行、有哪些设备。

原语里不出现任何真实处理器的寄存器、指令或中断控制器。同一套原语给 x86-64 目标的内核（星绽、DragonOS）和 RISC-V 目标的内核（Tock、BlueOS）用，语义没有按架构区分的地方。机器里也没有真实平台的设备：没有本地 APIC、IOAPIC、PLIC、CLINT、串口芯片、ACPI 表和 PCI 总线，只有 virtio-mmio 设备。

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
| 星绽 | 32 个文件 2,838 行 | 0 | 15 | 15 |
| DragonOS | 43 个文件 5,265 行 | 0 | 24 | 15 |
| Tock | 24 个文件 2,710 行 | 0 | 0 | 4 |
| BlueOS | 6 个文件 666 行 | 0 | 1 | 4 |

星绽在移植层外还有一处直接调原语的地方不是钩子：每 CPU 变量段的整段拷贝，它替换了原生的 `memcpy`（理由见 [`link_section_copy`](kernel-interface-semantics.md#r-ifs.memory.link-section)）。

## 原语总表
r[iface.primitives]

共 48 个。「类」见[上文](#r-iface.criteria)。最后四列是这个原语在各内核里有没有调用：A 星绽，D DragonOS，T Tock，B BlueOS。点原语名看它的语义。

### 时间与中断
r[iface.primitives.irq]

| 原语 | 做什么 | 类 | A | D | T | B |
|---|---|---|---|---|---|---|
| [`time_now`](kernel-interface-semantics.md#r-ifs.time) | 读虚拟时间 | 替 | ● | ● | ● | ● |
| [`timer_set`](kernel-interface-semantics.md#r-ifs.timer) | 设本 CPU 的定时器 | 替 | ● | ● | ● | ● |
| [`ipi_send`](kernel-interface-semantics.md#r-ifs.ipi) | 发核间中断 | 替 | ● | ● |  | ● |
| [`irq_line_set_target`](kernel-interface-semantics.md#r-ifs.irq-line) | 设备中断线送哪个 CPU | 替 |  | ● |  |  |
| [`irq_line_set_masked`](kernel-interface-semantics.md#r-ifs.irq-line) | 屏蔽、放开一条线 | 替 | ● | ● | ● |  |
| [`irq_line_ack`](kernel-interface-semantics.md#r-ifs.irq-line) | 应答一条线 | 替 | ● | ● | ● |  |
| [`irq_enable`](kernel-interface-semantics.md#r-ifs.irq-entry) | 开本 CPU 的中断 | 替 | ● | ● | ● | ● |
| [`irq_disable`](kernel-interface-semantics.md#r-ifs.irq-entry) | 关本 CPU 的中断 | 替 | ● | ● | ● | ● |
| [`irq_is_enabled`](kernel-interface-semantics.md#r-ifs.irq-entry) | 问中断开着没有 | 替 | ● | ● | ● | ● |
| [`register_irq_entry`](kernel-interface-semantics.md#r-ifs.irq-entry) | 登记中断入口 | 替 | ● | ● | ● | ● |
| [`wait_for_interrupt`](kernel-interface-semantics.md#r-ifs.wait) | 停机等中断 | 替 | ● | ● | ● | ● |

### CPU 与上下文切换
r[iface.primitives.cpu]

| 原语 | 做什么 | 类 | A | D | T | B |
|---|---|---|---|---|---|---|
| [`current_cpu`](kernel-interface-semantics.md#r-ifs.cpu) | 本 CPU 号 | 替 | ● | ● | ● | ● |
| [`cpu_count`](kernel-interface-semantics.md#r-ifs.cpu) | 有几个 CPU | 引 | ● | ● |  |  |
| [`start_cpu`](kernel-interface-semantics.md#r-ifs.cpu) | 启动一个 CPU | 替 | ● | ● |  | ● |
| [`cpu_stop`](kernel-interface-semantics.md#r-ifs.cpu) | 本 CPU 永久停下 | 替 | ● | ● |  |  |
| [`context_create`](kernel-interface-semantics.md#r-ifs.context) | 新建内核执行上下文 | 替 | ● | ● |  | ● |
| [`context_switch`](kernel-interface-semantics.md#r-ifs.context) | 切到另一个上下文 | 替 | ● | ● |  | ● |
| [`jump`](kernel-interface-semantics.md#r-ifs.jump) | 从保存的程序位置继续 | 替 | ● |  |  | ● |

### 引导信息、设备、输出、关机
r[iface.primitives.boot]

| 原语 | 做什么 | 类 | A | D | T | B |
|---|---|---|---|---|---|---|
| [`memory_map_len`](kernel-interface-semantics.md#r-ifs.memory-map) | 内存图有几条 | 引 | ● | ● |  |  |
| [`memory_map_entry`](kernel-interface-semantics.md#r-ifs.memory-map) | 取内存图的一条 | 引 | ● | ● |  |  |
| [`cmdline`](kernel-interface-semantics.md#r-ifs.cmdline) | 内核命令行 | 引 | ● | ● |  | ● |
| [`initrd`](kernel-interface-semantics.md#r-ifs.cmdline) | 初始内存盘 | 引 | ● |  |  |  |
| [`device_entry`](kernel-interface-semantics.md#r-ifs.device-entry) | 取一个设备的地址和中断线 | 引 | ● | ● |  |  |
| [`console_write`](kernel-interface-semantics.md#r-ifs.console) | 输出到控制台 | 替 | ● | ● | ● | ● |
| [`power_off`](kernel-interface-semantics.md#r-ifs.power-off) | 关机并给出退出码 | 替 | ● | ● | ● | ● |

### DMA
r[iface.primitives.dma]

| 原语 | 做什么 | 类 | A | D | T | B |
|---|---|---|---|---|---|---|
| [`dma_map`](kernel-interface-semantics.md#r-ifs.dma) | 把内存交给设备 | 记 | ● | ● | ● |  |
| [`dma_unmap`](kernel-interface-semantics.md#r-ifs.dma) | 把内存从设备收回 | 记 | ● | ● | ● |  |

### 内存记账
r[iface.primitives.memory]

| 原语 | 做什么 | 类 | A | D | T | B |
|---|---|---|---|---|---|---|
| [`alloc_pages`](kernel-interface-semantics.md#r-ifs.memory.pages) | 页分配器交出页帧 | 记 | ● | ● |  |  |
| [`dealloc_pages`](kernel-interface-semantics.md#r-ifs.memory.pages) | 页帧归还 | 记 | ● | ● |  |  |
| [`pool_born`](kernel-interface-semantics.md#r-ifs.memory.block) | 这段内存成为一个 Rust 分配（块） | 记 | ● | ● |  |  |
| [`pool_died`](kernel-interface-semantics.md#r-ifs.memory.block) | 块归还，可以只还一部分 | 记 | ● | ● |  |  |
| [`object_born`](kernel-interface-semantics.md#r-ifs.memory.object) | 分配器交出一个对象 | 记 | ● | ● | ● | ● |
| [`object_died`](kernel-interface-semantics.md#r-ifs.memory.object) | 对象归还（不带布局） | 记 |  |  | ● | ● |
| [`object_died_layout`](kernel-interface-semantics.md#r-ifs.memory.object) | 对象归还（带布局） | 记 | ● | ● |  |  |
| [`object_realloc_begin`](kernel-interface-semantics.md#r-ifs.memory.realloc) | 对象开始扩缩 | 记 |  |  |  | ● |
| [`object_realloc_end`](kernel-interface-semantics.md#r-ifs.memory.realloc) | 对象扩缩完成 | 记 |  |  |  | ● |
| [`vmap_born`](kernel-interface-semantics.md#r-ifs.memory.vmap) | 一段虚拟连续、物理不连续的内存成为一个对象 | 记 |  | ● |  |  |
| [`vmap_died`](kernel-interface-semantics.md#r-ifs.memory.vmap) | 上面那种对象结束 | 记 |  | ● |  |  |
| [`link_section_copy`](kernel-interface-semantics.md#r-ifs.memory.link-section) | 整段拷贝每 CPU 变量所在的链接段 | 替 | ● |  |  |  |

### 页表与快表
r[iface.primitives.page-table]

| 原语 | 做什么 | 类 | A | D | T | B |
|---|---|---|---|---|---|---|
| [`get_root_page_table`](kernel-interface-semantics.md#r-ifs.page-table.root) | 读页表根 | 替 | ● | ● |  |  |
| [`set_root_page_table`](kernel-interface-semantics.md#r-ifs.page-table.root) | 切换地址空间 | 替 | ● | ● |  |  |
| [`tlb_flush_addr`](kernel-interface-semantics.md#r-ifs.page-table.tlb) | 冲刷快表里的一页 | 替 | ● | ● |  |  |
| [`tlb_flush_all`](kernel-interface-semantics.md#r-ifs.page-table.tlb) | 冲刷整个快表 | 替 | ● | ● |  |  |

### 整块拷贝与可缺页访问
r[iface.primitives.bulk]

| 原语 | 做什么 | 类 | A | D | T | B |
|---|---|---|---|---|---|---|
| [`copy`](kernel-interface-semantics.md#r-ifs.bulk) | 整块拷贝，可缺页 | 替 | ● | ● |  |  |
| [`fill`](kernel-interface-semantics.md#r-ifs.bulk) | 整块填充，可缺页 | 替 | ● | ● |  |  |
| [`atomic_load_u32`](kernel-interface-semantics.md#r-ifs.bulk) | 原子读，可缺页 | 替 | ● | ● |  |  |
| [`atomic_cmpxchg_u32`](kernel-interface-semantics.md#r-ifs.bulk) | 原子比较交换，可缺页 | 替 | ● | ● |  |  |

### 用户程序
r[iface.primitives.user]

| 原语 | 做什么 | 类 | A | D | T | B |
|---|---|---|---|---|---|---|
| [`user_step`](kernel-interface-semantics.md#r-ifs.user) | 进用户态，直到它下次需要内核 | 替 | ● | ● | ● |  |

### 各内核共用的情况
r[iface.primitives.sharing]

- 星绽和 DragonOS 各用 42 个，BlueOS 20 个，Tock 17 个。每个原语至少有一个内核在用。
- 四个内核都用的 11 个：`time_now`、`timer_set`、`irq_enable`、`irq_disable`、`irq_is_enabled`、`register_irq_entry`、`wait_for_interrupt`、`current_cpu`、`console_write`、`power_off`、`object_born`。两个或三个内核用的 30 个。
- 没有的特性就不用对应的原语。Tock 和 BlueOS 没有页表和页帧分配器，板子信息是编译时常量；Tock 单核，内核没有多条执行流；BlueOS 的 KMiri 板没有用户态，也没有设备。
- 只有一个内核用的 7 个：

| 原语 | 内核 | 为什么只有它 |
|---|---|---|
| `irq_line_set_target` | DragonOS | 它的中断芯片接口有「送哪个 CPU」这一项，每条线启用时调一次，目标恒为 0 号 CPU。星绽和 Tock 让设备中断线停在默认的 0 号 CPU |
| `initrd` | 星绽 | DragonOS 的初始内存盘编在内核映像里；Tock、BlueOS 没有 |
| `object_realloc_begin` `object_realloc_end` | BlueOS | 只有它的分配器自带原地扩缩 |
| `vmap_born` `vmap_died` | DragonOS | 它的 vmalloc 把一个对象放在不连续的页帧上 |
| `link_section_copy` | 星绽 | 只有它把一个链接段整段拷给每个从核 |

<details>
<summary>源代码</summary>

- 原语的入口都在解释器的 `foreign_items.rs`，按组：[时间、定时器、核间中断和设备中断线][fi-time]、[输出与关机][fi-output]、[找设备][fi-device]、[中断总开关、停机和入口][fi-irq]、[引导信息][fi-boot]、[用户程序][fi-user]、[CPU][fi-cpu]、[`jump`][fi-jump]、[上下文][fi-context]、[页帧][fi-pages]、[对象与虚拟连续对象][fi-object]、[块][fi-pool]、[DMA][fi-dma]、[扩缩][fi-realloc]、[页表根与快表][fi-pt]、[链接段拷贝][fi-link-copy]、[整块操作][fi-bulk]。
- 背后的实现：[块与对象][kernel-object]、[设备访问内存][dma-rs]、[中断源与设备中断线][irq-rs]、[用户程序][user-rs]、[机器描述][config]。
- 各内核声明和调用原语的地方：[星绽][ast-arch]、[DragonOS][dos-arch]、[Tock][tock-arch]、[BlueOS][bos-arch] 和它的[分配器通知][bos-notify]。

</details>

[kmiri]: https://github.com/KMiri-rs/KMiri/tree/5bbf41bb59e9268d339e0b36fdbf507e87dc4222
[ast]: https://github.com/KMiri-rs/asterinas/tree/f4822c515f6525d84da8c10b6eb0aa960828e0de
[dos]: https://github.com/KMiri-rs/DragonOS/tree/15234732d9152ce3e7afb63699284c2e57c8d44e
[tock]: https://github.com/KMiri-rs/tock/tree/3f97e5a4b45045a91534ca0f0ec574158114bc0b
[bos]: https://github.com/KMiri-rs/vivoblueos-kernel/tree/4127846383269dbc52ffc9900c1dd019028501f1
[port-neutral]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/tool/port-neutral.py
[port-neutral-toml]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/tool/port-neutral.toml
[port-audit]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/tool/port-audit.py
[fi-time]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/foreign_items.rs#L1003-L1053
[fi-output]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/foreign_items.rs#L1054-L1088
[fi-device]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/foreign_items.rs#L1089-L1116
[fi-irq]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/foreign_items.rs#L1117-L1205
[fi-boot]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/foreign_items.rs#L1206-L1254
[fi-user]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/foreign_items.rs#L1255-L1264
[fi-cpu]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/foreign_items.rs#L1265-L1305
[fi-jump]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/foreign_items.rs#L1306-L1374
[fi-context]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/foreign_items.rs#L1375-L1430
[fi-pages]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/foreign_items.rs#L1431-L1457
[fi-object]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/foreign_items.rs#L1458-L1494
[fi-pool]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/foreign_items.rs#L1495-L1511
[fi-dma]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/foreign_items.rs#L1512-L1530
[fi-realloc]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/foreign_items.rs#L1531-L1546
[fi-pt]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/foreign_items.rs#L1547-L1569
[fi-link-copy]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/foreign_items.rs#L1570-L1586
[fi-bulk]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/foreign_items.rs#L1587-L1674
[kernel-object]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/alloc_addresses/kernel_object.rs
[dma-rs]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/mirch/dma.rs
[irq-rs]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/mirch/irq.rs
[user-rs]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/shims/kmiri_user.rs
[config]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/mirch/config_toml.rs
[ast-arch]: https://github.com/KMiri-rs/asterinas/tree/f4822c515f6525d84da8c10b6eb0aa960828e0de/ostd/src/arch/miri
[dos-arch]: https://github.com/KMiri-rs/DragonOS/blob/15234732d9152ce3e7afb63699284c2e57c8d44e/kernel/src/arch/kmiri/primitives.rs
[tock-arch]: https://github.com/KMiri-rs/tock/blob/3f97e5a4b45045a91534ca0f0ec574158114bc0b/arch/kmiri/src/machine.rs
[bos-arch]: https://github.com/KMiri-rs/vivoblueos-kernel/blob/4127846383269dbc52ffc9900c1dd019028501f1/kernel/kernel/src/arch/kmiri/mod.rs
[bos-notify]: https://github.com/KMiri-rs/vivoblueos-kernel/blob/4127846383269dbc52ffc9900c1dd019028501f1/kernel/kernel/src/allocator/notify.rs
