# 内核接口

本章讲一个内核怎样接入 KMiri：解释器向内核提供哪些东西，内核为此允许改哪些地方，四个内核各用了什么。每个原语的准确语义、机器描述的写法和报错的读法在[下一章](kernel-interface-semantics.md)。

所有数字和「谁在用」都按这些版本核对：KMiri [313f646][kmiri]，星绽 [9b048c7][ast]，DragonOS [a114daf][dos]，Tock [0b8e25c][tock]，BlueOS [4fd6074][bos]。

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

一件事能用前三个面解决，就不做原语。剩下的要同时满足两条：

- 它涉及的状态会改变接下来执行哪条 MIR，或者改变一次访问违不违反规则（Rust 的，或机器的）。
- 只看 MIR 得不到它：看不出发生了什么，读不出状态是多少，或者表达不了结果（例如「这次访问缺页了，处理完再接着」）。

例如开关中断，在真机上是一条特权指令，MIR 里没有对应的语句；分配器交出一块内存，在代码里只是算出一个指针；新建一条执行流，在真机上只是往栈里填几个数。三者都决定后面的执行或判定，又都看不出来，所以都做成原语。

原语只改变或读出机器的状态，不判断对错；对错由 KMiri 按记下的状态判断。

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

1. **切换点**：选中移植层的那处 `cfg`；以及把上层内核里碰真实硬件的「如果是 x86-64」改成「x86-64 且不是 KMiri」，走内核给其它架构准备的分支。这两种只改条件，不改代码。内核本来就在移植层外按架构各写一份的地方（启动入口、内联汇编、早期日志、读写用户寄存器），给 KMiri 也加一份，尽量只调移植层的函数。
2. **移植层**：用原语实现内核自己的架构接口。里面不出现真实处理器的寄存器、指令、中断控制器，也不复用原生架构目录的源文件。
3. **钩子**：内核自己的函数，集中在一个叫 `memory_hooks` 的模块里，在内核交出、收回内存的地方调用，包括分配器的边界和把内存交给设备的地方。名字只说内核做了什么，不提 KMiri 和它的原语；默认什么也不做，指针原样返回，由移植层换成调原语的实现（[有哪些，和一个例外](#r-iface.porting.hooks)）。换不换只在这个模块里用一处编译条件决定。

另单列一类**测试入口胶水**（怎么枚举测试、怎么打印结果），不许改内核行为。三类之外的改动逐条写理由，现在有[四处](#r-iface.porting.other)在 KMiri 下换了实现。

两个工具检查这条规范，不合规就以失败退出：

- [`tool/port-neutral.py`][port-neutral] 查第 2 条：在移植层里找真实寄存器、指令、中断控制器、平台和架构的名字。上层内核强制要求的名字写进[例外表][port-neutral-toml]，每条写理由。
- [`tool/port-audit.py`][port-audit] 查移植层之外：列出每一处 `cfg(miri)` 和类似条件并归类，碰到没有规则覆盖的位置就报出来。

| 内核 | 移植层大小 | 真实硬件的名字 | 例外 | 移植层外调用钩子的地方 |
|---|---|---|---|---|
| 星绽 | 33 个文件 2,948 行 | 0 | 15 | 19 |
| DragonOS | 44 个文件 5,405 行 | 0 | 24 | 15 |
| Tock | 27 个文件 2,854 行 | 0 | 0 | 10 |
| BlueOS | 7 个文件 776 行 | 0 | 1 | 11 |

前三个数由 `port-neutral.py` 数出。BlueOS 的移植层除了 `arch/kmiri`，还算上 KMiri 板的目录和给第三方库 `semihosting` 的一个补丁；这两处不直接调原语，只调 `arch/kmiri` 里的函数，例如补丁关机时调它导出的 `kmiri_power_off`。最后一列数的是源码里写着 `memory_hooks::` 的函数调用，不算钩子模块自己。四个内核在移植层外的代码里都不出现原语的名字。

### 钩子
r[iface.porting.hooks]

| 钩子 | 什么时候调 | 移植层调的原语 | 谁在用 |
|---|---|---|---|
| `frames_allocated` | 页分配器交出页帧；星绽是在页帧的元数据槽被占用时 | `alloc_pages`；DragonOS 接着调 `pool_born` | 星绽、DragonOS |
| `frames_freed` | 页帧收回之前 | `dealloc_pages`；DragonOS 先调 `pool_died` | 星绽、DragonOS |
| `block_created` | 已经分到的一段内存，从此当成一整块 Rust 内存用，例如 slab、页表页、虚拟连续内存 | `pool_born` | 星绽、DragonOS |
| `block_destroyed` | 这样的一段不再用 | `pool_died` | DragonOS |
| `object_allocated` | 分配器选好地址之后、交给调用者之前；返回调用者该用的指针 | `object_born` | 四个 |
| `object_freed` | 对象归还给分配器之前；返回分配器该用的指针 | `object_died` | 四个 |
| `object_realloc_begin`、`object_realloc_end` | 分配器扩缩一个对象之前、之后，对象可能搬到新地址 | 同名的两个 | BlueOS |
| `dma_mapped`、`dma_unmapped` | 把内存交给设备、从设备收回 | `dma_map`、`dma_unmap` | 星绽、DragonOS、Tock |

星绽没有 `block_destroyed`：任务的栈由架构层直接调用 `kern_miri_pool_died`，其余的块随页帧一起结束。它另有三个自己的钩子：

- `early_frames_allocated`：启动早期的分配器交出页帧。
- `frame_metadata_ready`：全部页帧的元数据初始化完了。在这之前占用元数据槽的页帧，要么早期分配器已经交出过，要么本来就不可用，不能再报一次。
- `copy_cpu_local_section`：给每个从核拷一份每 CPU 变量。只有它的默认实现要做事，就是原来那次 `memcpy`；移植层换成 [`link_section_copy`](kernel-interface-semantics.md#r-ifs.memory.link-section)。

除了 `copy_cpu_local_section`，钩子只影响 KMiri 查得准不准，不影响内核怎么跑：漏调或错调，会造成误报或漏报，不会让内核分到别的地址。

### 不是钩子的改动
r[iface.porting.other]

除了上面说的切换点和钩子，移植层外还有四处不分架构的代码在 KMiri 下换了实现：

| 内核 | 在哪 | KMiri 下怎么做 | 为什么 |
|---|---|---|---|
| 星绽 | 页分配器交出要求清零的页（[`frame/allocator.rs`][ast-zero]，单页、多页各一处） | 不用 `write_bytes`，改调移植层里的清零函数，它用 `copy` 原语整页写 | 刚交出的页还是[裸内存](kernel-interface-semantics.md#r-ifs.memory)，普通的 Rust 写碰不了，只能用 volatile 读写或整块拷贝的原语，这里用后者。结果一样 |
| DragonOS | 内核栈的大小（[`kstack.rs`][dos-stack]） | 大小和对齐都是 128 KiB，原生是 32 KiB | 解释执行没有内联，每个局部变量各占一块，32 KiB 和 64 KiB 在启动时就溢出。所以按原生大小才会发生的栈溢出查不到 |
| DragonOS | 静态分支（[`static-keys`][dos-key]） | 直接读开关的值决定走哪边 | 原生靠改写机器指令，KMiri 没有机器码可改。改写指令的代码因此查不到 |
| Tock | 设备寄存器的指针（[`static_ref.rs`][tock-ref]） | 运行时用同一个地址重新取一次指针 | 地址在 `const` 里写成整数，得到的指针没有来源，解释器不能直接用它访问。访问的地址不变 |

`port-audit.py` 把这四处归在 `cut` 一类。

按架构各写一份的地方也有同样的限制：给 KMiri 加的那一份代替了原来的汇编，原来的汇编就查不到。例如 DragonOS 有 7 个用汇编写的 futex 访问函数，KMiri 下跑的是照着翻译的 Rust；它的 `ptrace` 读机器没有的通用寄存器，得到 0。

修内核自己的 bug、适配较新的编译器，和少量不改行为的整理（例如放宽可见性），也会改到移植层外的代码，原生构建同样生效，不算在这里。

## 原语总表
r[iface.primitives]

共 35 个。最后四列是这个原语在各内核里有没有调用：A 星绽，D DragonOS，T Tock，B BlueOS。点原语名看它的语义。

### 时间与中断
r[iface.primitives.irq]

| 原语 | 做什么 | A | D | T | B |
|---|---|---|---|---|---|
| [`time_now`](kernel-interface-semantics.md#r-ifs.time) | 读虚拟时间 | ● | ● | ● | ● |
| [`timer_set`](kernel-interface-semantics.md#r-ifs.timer) | 设本 CPU 的定时器 | ● | ● | ● | ● |
| [`ipi_send`](kernel-interface-semantics.md#r-ifs.ipi) | 发核间中断 | ● | ● |  | ● |
| [`irq_line_set_masked`](kernel-interface-semantics.md#r-ifs.irq-line) | 屏蔽、放开一条线 | ● | ● | ● |  |
| [`irq_line_ack`](kernel-interface-semantics.md#r-ifs.irq-line) | 应答一条线 | ● | ● | ● |  |
| [`irq_enable`](kernel-interface-semantics.md#r-ifs.irq-entry) | 开本 CPU 的中断 | ● | ● | ● | ● |
| [`irq_disable`](kernel-interface-semantics.md#r-ifs.irq-entry) | 关本 CPU 的中断 | ● | ● | ● | ● |
| [`irq_is_enabled`](kernel-interface-semantics.md#r-ifs.irq-entry) | 问中断开着没有 | ● | ● | ● | ● |
| [`register_irq_entry`](kernel-interface-semantics.md#r-ifs.irq-entry) | 登记中断入口 | ● | ● | ● | ● |
| [`wait_for_interrupt`](kernel-interface-semantics.md#r-ifs.wait) | 停机等中断 | ● | ● | ● | ● |

### CPU 与上下文切换
r[iface.primitives.cpu]

| 原语 | 做什么 | A | D | T | B |
|---|---|---|---|---|---|
| [`current_cpu`](kernel-interface-semantics.md#r-ifs.cpu) | 本 CPU 号 | ● | ● | ● | ● |
| [`start_cpu`](kernel-interface-semantics.md#r-ifs.cpu) | 启动一个 CPU | ● | ● |  | ● |
| [`cpu_stop`](kernel-interface-semantics.md#r-ifs.cpu) | 本 CPU 永久停下 | ● | ● |  |  |
| [`context_create`](kernel-interface-semantics.md#r-ifs.context) | 新建内核执行上下文 | ● | ● |  | ● |
| [`context_switch`](kernel-interface-semantics.md#r-ifs.context) | 切到另一个上下文 | ● | ● |  | ● |
| [`jump`](kernel-interface-semantics.md#r-ifs.jump) | 从保存的程序位置继续 | ● |  |  | ● |

### 关机
r[iface.primitives.boot]

| 原语 | 做什么 | A | D | T | B |
|---|---|---|---|---|---|
| [`power_off`](kernel-interface-semantics.md#r-ifs.power-off) | 关机并给出退出码 | ● | ● | ● | ● |

### DMA
r[iface.primitives.dma]

| 原语 | 做什么 | A | D | T | B |
|---|---|---|---|---|---|
| [`dma_map`](kernel-interface-semantics.md#r-ifs.dma) | 把内存交给设备 | ● | ● | ● |  |
| [`dma_unmap`](kernel-interface-semantics.md#r-ifs.dma) | 把内存从设备收回 | ● | ● | ● |  |

### 内存记账
r[iface.primitives.memory]

| 原语 | 做什么 | A | D | T | B |
|---|---|---|---|---|---|
| [`alloc_pages`](kernel-interface-semantics.md#r-ifs.memory.pages) | 页分配器交出页帧 | ● | ● |  |  |
| [`dealloc_pages`](kernel-interface-semantics.md#r-ifs.memory.pages) | 页帧归还 | ● | ● |  |  |
| [`pool_born`](kernel-interface-semantics.md#r-ifs.memory.block) | 这段内存成为一个 Rust 分配（块），页帧可以不连续 | ● | ● |  |  |
| [`pool_died`](kernel-interface-semantics.md#r-ifs.memory.block) | 块归还，可以只还一部分 | ● | ● |  |  |
| [`object_born`](kernel-interface-semantics.md#r-ifs.memory.object) | 分配器交出一个对象 | ● | ● | ● | ● |
| [`object_died`](kernel-interface-semantics.md#r-ifs.memory.object) | 对象归还，布局不符就报错 | ● | ● | ● | ● |
| [`object_realloc_begin`](kernel-interface-semantics.md#r-ifs.memory.realloc) | 对象开始扩缩 |  |  |  | ● |
| [`object_realloc_end`](kernel-interface-semantics.md#r-ifs.memory.realloc) | 对象扩缩完成 |  |  |  | ● |
| [`link_section_copy`](kernel-interface-semantics.md#r-ifs.memory.link-section) | 整段拷贝每 CPU 变量所在的链接段 | ● |  |  |  |

### 页表与快表
r[iface.primitives.page-table]

| 原语 | 做什么 | A | D | T | B |
|---|---|---|---|---|---|
| [`set_root_page_table`](kernel-interface-semantics.md#r-ifs.page-table.root) | 切换地址空间 | ● | ● |  |  |
| [`tlb_flush_addr`](kernel-interface-semantics.md#r-ifs.page-table.tlb) | 冲刷快表里的一页 | ● | ● |  |  |
| [`tlb_flush_all`](kernel-interface-semantics.md#r-ifs.page-table.tlb) | 冲刷整个快表 | ● | ● |  |  |

### 整块拷贝与可缺页访问
r[iface.primitives.bulk]

| 原语 | 做什么 | A | D | T | B |
|---|---|---|---|---|---|
| [`copy`](kernel-interface-semantics.md#r-ifs.bulk) | 整块拷贝，可缺页 | ● | ● |  |  |
| [`atomic_load_u32`](kernel-interface-semantics.md#r-ifs.bulk) | 原子读，可缺页 | ● | ● |  |  |
| [`atomic_cmpxchg_u32`](kernel-interface-semantics.md#r-ifs.bulk) | 原子比较交换，可缺页 | ● | ● |  |  |

### 用户程序
r[iface.primitives.user]

| 原语 | 做什么 | A | D | T | B |
|---|---|---|---|---|---|
| [`user_step`](kernel-interface-semantics.md#r-ifs.user) | 进用户态，直到它下次需要内核 | ● | ● | ● |  |

上表按本章列出的四个内核和固定版本统计。Redox 适配分支还通过 [用户线程创建、fork 和退出接口](kernel-userspace.md#r-kernel-userspace.handoff)管理进程内的多条执行流。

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
- 各内核声明和调用原语的地方：[星绽][ast-arch]、[DragonOS][dos-arch]、[Tock][tock-arch]、[BlueOS][bos-arch]。
- 钩子的定义，和每个钩子什么时候调：[星绽][ast-hooks]、[DragonOS][dos-hooks]、[Tock][tock-hooks]、[BlueOS][bos-hooks]。

</details>

[kmiri]: https://github.com/KMiri-rs/KMiri/tree/313f646461c6d992e05143a452096a3745f275af
[ast]: https://github.com/KMiri-rs/asterinas/tree/9b048c7aae5b2ebf70d1951f9a23945eb2beae07
[dos]: https://github.com/KMiri-rs/DragonOS/tree/a114dafd8ca2e0523d9cd966d8e97c3244c92e2f
[tock]: https://github.com/KMiri-rs/tock/tree/0b8e25cb7e339c1603ef49d1a7488dbe0a0ab986
[bos]: https://github.com/KMiri-rs/vivoblueos-kernel/tree/4fd60743fbd14f79e841c52117c9b0b4b6ee9def
[ast-zero]: https://github.com/KMiri-rs/asterinas/blob/9b048c7aae5b2ebf70d1951f9a23945eb2beae07/ostd/src/mm/frame/allocator.rs#L61-L70
[dos-stack]: https://github.com/KMiri-rs/DragonOS/blob/a114dafd8ca2e0523d9cd966d8e97c3244c92e2f/kernel/src/process/kstack.rs#L197-L209
[dos-key]: https://github.com/KMiri-rs/DragonOS/blob/a114dafd8ca2e0523d9cd966d8e97c3244c92e2f/kernel/crates/static-keys/src/lib.rs#L539-L581
[tock-ref]: https://github.com/KMiri-rs/tock/blob/0b8e25cb7e339c1603ef49d1a7488dbe0a0ab986/kernel/src/utilities/static_ref.rs#L62-L74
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
[ast-arch]: https://github.com/KMiri-rs/asterinas/tree/9b048c7aae5b2ebf70d1951f9a23945eb2beae07/ostd/src/arch/miri
[dos-arch]: https://github.com/KMiri-rs/DragonOS/blob/a114dafd8ca2e0523d9cd966d8e97c3244c92e2f/kernel/src/arch/kmiri/primitives.rs
[tock-arch]: https://github.com/KMiri-rs/tock/blob/0b8e25cb7e339c1603ef49d1a7488dbe0a0ab986/arch/kmiri/src/machine.rs
[bos-arch]: https://github.com/KMiri-rs/vivoblueos-kernel/blob/4fd60743fbd14f79e841c52117c9b0b4b6ee9def/kernel/kernel/src/arch/kmiri/mod.rs
[ast-hooks]: https://github.com/KMiri-rs/asterinas/blob/9b048c7aae5b2ebf70d1951f9a23945eb2beae07/ostd/src/mm/memory_hooks.rs
[dos-hooks]: https://github.com/KMiri-rs/DragonOS/blob/a114dafd8ca2e0523d9cd966d8e97c3244c92e2f/kernel/src/mm/memory_hooks.rs
[tock-hooks]: https://github.com/KMiri-rs/tock/blob/0b8e25cb7e339c1603ef49d1a7488dbe0a0ab986/kernel/src/memory_hooks.rs
[bos-hooks]: https://github.com/KMiri-rs/vivoblueos-kernel/blob/4fd60743fbd14f79e841c52117c9b0b4b6ee9def/kernel/kernel/src/allocator/memory_hooks.rs
