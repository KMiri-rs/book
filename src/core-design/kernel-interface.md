# 内核接口

本章讲一个内核怎样接入 KMiri：解释器向内核提供哪些东西，内核为此允许改哪些地方。所有数字和「谁在用」都按下面这些版本核对：KMiri [4fd5750][kmiri]，星绽 [c3fd7b1][ast]，DragonOS [5108837][dos]，Tock [e4e8aeb][tock]，BlueOS [2f37775][bos]。

## 接口的三个面
r[iface.faces]

| 面 | 是什么 | 内核要不要为它改代码 |
|---|---|---|
| 机器描述 | `kmiri.toml`：内存图、CPU 数、有哪些设备、寄存器初值、链接段、内存池、用户程序 | 不改 |
| 指令拦截 | 内核照原生的写法写，解释器认出来交给机器模型：volatile 读写落在设备寄存器窗口就交给设备；`core::arch` 内建函数 `__cpuid_count`、`_rdtsc`、`_rdrand64_step` | 不改 |
| 显式原语 | Rust 写不出来的事，内核调一个 `kern_miri_*` 函数告诉解释器 | 改，只限 [移植规范](#r-iface.porting) 里的三类位置 |

## 什么才做成原语
r[iface.criteria]

一件事只有满足下面三条理由之一，才做成显式原语；前两个面能解决的，不做原语。

- **指令替身**：原生是特权指令或汇编，例如开关中断、写页表根、冲刷快表、停机、端口读写、上下文切换、带异常表的用户内存拷贝。
- **语义通知**：解释器从代码里看不出来的事件，例如分配器交出或收回了一块内存、驱动把一段内存交给设备。原生构建下这类调用是空操作。
- **引导信息**：原生由引导程序放进寄存器或内存交给内核的东西，例如内存图、命令行、initrd、ACPI 表地址。

按这条，CPUID、设备寄存器读写、逐项取链接段都不设原语：前两个有指令拦截，第三个由机器描述里的 `[[link_section]]` 把整段当成一个数组交给内核。

## 移植规范
r[iface.porting]

一个内核接入 KMiri，只允许三类改动：

1. **一处切换点**：选中 `arch/kmiri`。
2. **`arch/kmiri`**：用原语实现内核自己的 arch 接口。原生 arch 里不含汇编和特权指令的文件原样复用；碰 Rust 内存的汇编译成 Rust，或换成对应原语；硬件一律走机器模型，不写桩。
3. **通知钩子**：插在内核自己的分配器边界，以及 DMA 交出、收回的地方。原生构建下是空操作。

另单列一类**测试入口胶水**：怎么枚举测试、怎么打印结果，不许改变内核行为。三类之外的 `cfg(miri)` 要么清零，要么逐条写理由。[`tool/port-audit.py`][port-audit] 对每个内核列出 arch 层外所有这类位置并归类，碰到没有规则覆盖的位置就以失败退出。

## 原语一览
r[iface.primitives]

接口共 45 个原语，名字都带 `kern_miri_` 前缀，下表省略。最后四列是这个原语在各内核里有没有调用：A 星绽，D DragonOS，T Tock，B BlueOS。解释器另有一个 `kern_miri_test_raise_irq`，只给解释器自测用来直接挂起一个中断，不算接口。

### CPU 状态
r[iface.primitives.cpu]

解释器只提供与架构无关的效果，外加一份只存取的寄存器文件；x86 指令或 RISC-V CSR 怎样对到这些原语，是各内核 arch 层的事。

| 原语 | 语义 | 原生对应 | A | D | T | B |
|---|---|---|---|---|---|---|
| `irq_enable()` `irq_disable()` `irq_is_enabled()` | 当前 CPU 的中断总开关 | `sti`/`cli`/读 RFLAGS；`mstatus.MIE` | ● | ● | ● | ● |
| `irq_source_set_enabled(vector, on)` | CPU 一级按中断源开关 | RISC-V `mie` | | | ● | ● |
| `irq_source_is_pending(vector)` | CPU 一级查中断源是否挂起 | RISC-V `mip` | | | ● | |
| `current_cpu()` | 当前 CPU 号 | APIC ID；`mhartid` | | ● | ● | ● |
| `cpu_reg_read(kind, index)` `cpu_reg_write(kind, index, value)` | 每个 CPU 一份寄存器文件，只存取，没有别的效果；初值由 `[[cpu_reg]]` 给 | `rdmsr`/`wrmsr`、控制寄存器、段寄存器等 | ● | ● | | |
| `get_root_page_table()` `set_root_page_table(paddr)` | 页表根寄存器，写入即切换地址空间 | CR3；`satp` | ● | ● | | |
| `tlb_flush_addr(vaddr)` `tlb_flush_all(global)` | 冲刷快表 | `invlpg`、重写 CR3/CR4 | ● | ● | | |

星绽不调 `current_cpu`：它原生就从 CPU 本地变量取 CPU 号，不读 APIC ID。

### 控制转移
r[iface.primitives.control]

| 原语 | 语义 | 原生对应 | A | D | T | B |
|---|---|---|---|---|---|---|
| `register_irq_entry(f)` | 登记中断入口，机器模型投递中断时调用 `f(vector)` | IDT 与入口汇编；`mtvec` | ● | ● | ● | ● |
| `wait_for_interrupt(enable_irq)` | 停机等中断；`true` 表示「开中断并停机」这一个不可分的动作 | `hlt`、`wfi`；`sti; hlt` | ● | ● | ● | ● |
| `start_cpu(cpu, func, arg, stack_end, stack_size)` | 启动一个从核，从 `func(arg)` 开始，中断关着，继承页表根 | INIT/SIPI 与从核入口汇编 | ● | ● | | ● |
| `context_create(func, arg, stack_end, stack_size)` | 新建一个内核执行上下文，首次切入时从 `func(arg)` 开始 | 在新栈上摆好首次切换要弹出的寄存器帧 | ● | ● | | ● |
| `context_switch(id)` | 保存当前上下文，切到 `id` | 上下文切换汇编 | ● | ● | | ● |
| `jump(pc, regs, nregs)` | 从一个保存下来的 pc 继续执行 | `iret`/`mret` 回到被打断的上下文 | ● | | | ● |
| `user_step(ctx, pc, prev_ret, out)` | 让用户程序走到下一次陷入（系统调用、缺页、中断、访问内存） | 进用户态的指令与陷入入口汇编 | ● | ● | ● | |
| `semihosting(op, param)` | [半主机调用][semi]，支持控制台、时钟、命令行与退出 | RISC-V 半主机指令序列 | | | ● | ● |

关着中断停机（`wait_for_interrupt(false)`）时，两种架构的行为不同，解释器按机器描述里有没有 CLINT 或 PLIC 区分。RISC-V 的 `wfi`：有中断挂起就醒来，接着往下执行，等开了中断才进中断入口。x86 的 `cli; hlt`：可屏蔽中断叫不醒，只有 NMI 这类事件可以，而 KMiri 没有这类事件，所以这个 CPU 从此不再运行；所有 CPU 都停下后，这次执行结束。

用户程序的步骤里可以写「在用户态计算 N 纳秒」（`run`）。这段时间里，这个 CPU 留在用户态，不执行内核代码，别的 CPU 照常运行。它能响应的中断到了，`user_step` 就提前返回；没算完的时间，等内核回到用户态再接着算。机器描述没有打开 `[irq]` 时，没有中断能打断它，时钟一次走完这段时间。

没有「结束上下文」的原语：一个内核栈所在的内存被释放时，栈在上面的上下文随之结束。

### 引导信息
r[iface.primitives.boot]

| 原语 | 语义 | A | D |
|---|---|---|---|
| `memory_map_len()` `memory_map_entry(index, base, len, kind)` | 固件内存图 | ● | ● |
| `cmdline(len)` | 内核命令行 | ● | ● |
| `initrd(len)` | initrd 的位置和长度 | ● | |
| `acpi_rsdp()` | ACPI 根表地址 | ● | ● |

Tock 和 BlueOS 的板级信息是编译时常量，原生也不走引导协议，所以不用这一组。

### 设备
r[iface.primitives.device]

| 原语 | 语义 | 原生对应 | A | D | T | B |
|---|---|---|---|---|---|---|
| `port_read(port, size)` `port_write(port, size, value)` | x86 端口读写，交给设备总线 | `in`/`out` | ● | ● | | |
| `dma_map(ptr, len, dir)` `dma_unmap(ptr, len)` | 内核把 `ptr` 起 `len` 字节交给设备，或收回。`dir`：0 设备只读，1 设备只写，2 都可以 | 驱动的 DMA 映射与解除映射 | ● | ● | ● | |

设备寄存器不设原语：volatile 读写由解释器拦截后交给设备。BlueOS 在 KMiri 的配置里没有会访问内存的设备，所以不调 `dma_map`。DMA 的检查规则见 [内核之外的访问者](#r-iface.external)。

### 内存记账
r[iface.primitives.memory]

| 原语 | 语义 | A | D | T | B |
|---|---|---|---|---|---|
| `alloc_pages(paddr, count)` `dealloc_pages(paddr, count)` | 页帧层：页分配器交出、收回页帧 | ● | ● | | |
| `pool_born(ptr, size, align)` `pool_died(ptr, size)` | 块层：这段内存从现在起是一个 Rust 分配；归还（可以只还一部分），上面的对象随之结束 | ● | ● | | |
| `object_born(ptr, size, align)` | 对象层：分配器交出一个对象 | ● | ● | ● | ● |
| `object_died(ptr)` | 对象归还，分配器接口不带布局 | | | ● | ● |
| `object_died_layout(ptr, size, align)` | 对象归还，接口带布局，布局不符即报 | ● | ● | | |
| `object_realloc_begin(ptr)` `object_realloc_end(old, new, size, align)` | 分配器自带的原地扩缩 | | | | ● |
| `vmap_born(ptr, size)` `vmap_died(ptr)` | 虚拟连续对象：一个对象落在不连续的页帧上 | | ● | | |

三层的含义见 [内存三层模型](#r-iface.memory)。Tock 和 BlueOS 没有页帧层，块由机器描述里的 `[[pool]]` 静态给出。

### 链接段
r[iface.primitives.link-section]

| 原语 | 语义 | A |
|---|---|---|
| `link_section_copy(name, name_len, dst)` | 把一个链接段整段拷到 `dst`，段里每个静态变量在副本里各是一个分配 | ● |

原生可以一次 `memcpy` 拷完一个链接段，因为链接器把同名段的静态变量排成一段连续内存；在 Miri 里每个静态变量是一个独立分配，一次拷贝不能跨分配，所以要这个原语。只有星绽把 `.cpu_local` 段整段拷给每个从核。

### 整块内存操作
r[iface.primitives.bulk]

| 原语 | 语义 | 原生对应 | A | D |
|---|---|---|---|---|
| `copy(dst, src, len, fault)` | 拷贝 | 内核的 `memcpy`；带异常表的 `rep movsb` | ● | ● |
| `fill(dst, byte, len, fault)` | 填充 | `memset`；带异常表的 `rep stosb` | ● | ● |
| `atomic_load_u32(ptr, fault)` | 原子读 | 带异常表的 `mov` | ● | ● |
| `atomic_cmpxchg_u32(ptr, old, new, fault)` | 原子比较交换 | 带异常表的 `lock cmpxchg` | ● | ● |

`fault` 非空时按页表逐页走，在第一个缺页的字节停下，把出错信息填进 `fault`；为空表示不该缺页，缺了就报错。裸页帧只能靠这一组原语和 volatile 读写来碰。

### 各内核共用的情况
r[iface.primitives.sharing]

- 四个内核都调的有 6 个：中断开关三个、`register_irq_entry`、`wait_for_interrupt`、`object_born`。
- 只有一个内核调的有 7 个，对应这个内核独有的 5 个特性：

| 原语 | 内核 | 为什么只有它 |
|---|---|---|
| `irq_source_is_pending` | Tock | 原生读 `mip`；BlueOS 原生不读，x86 的挂起状态在本地 APIC 的寄存器里 |
| `initrd` | 星绽 | DragonOS 在 KMiri 下用编进内核镜像的 initramfs（和它的 PVH 启动方式一样），不经引导程序传入；Tock、BlueOS 没有 initrd |
| `link_section_copy` | 星绽 | 只有星绽把一个链接段整段拷给每个从核 |
| `object_realloc_begin` `object_realloc_end` | BlueOS | 只有它的分配器有原地扩缩 |
| `vmap_born` `vmap_died` | DragonOS | 它的 vmalloc 把一个对象放在不连续的页帧上；星绽只查过内核栈（连续页帧），其余分配还没查 |

## 内存三层模型
r[iface.memory]

| 层 | 怎么来 | 内核能怎么碰 | 解释器查什么 |
|---|---|---|---|
| 页帧（裸内存） | `alloc_pages` | 只能用 volatile 读写和整块操作原语；不是 Rust 分配，不能建引用 | 是否初始化、重复分配、重复释放、释放后使用；不查数据竞争和别名 |
| 块（Rust 分配） | 在已分配的页帧上 `pool_born`；没有页帧层的内核用 `[[pool]]` | 任何 Rust 访问 | Miri 的全部检查，边界是整块 |
| 对象 | 在块里（或直接在裸页帧上、从页边界起）`object_born` | 任何 Rust 访问 | 同上，边界是对象自己：越界、释放后使用、二次释放、布局不符 |

页帧的状态：

```
未使用 --alloc_pages--> 无类型（裸内存） --pool_born--> 有类型（块）
   ^                        |    ^                          |
   +------dealloc_pages-----+    +--------pool_died---------+
   +------------------------dealloc_pages-------------------+
```

- `pool_born` 落在页帧上时，块继承页帧原有的字节和初始化状态，所以先清零再声明成块的页表页读出来是 0，不会误报未初始化。
- 块有自己的创建时刻：另一个 CPU 和创建块的线程之间没有同步就碰这段内存，算数据竞争。
- 页帧状态不对就报错，例如对没分配的页帧 `pool_born`、和活着的块重叠。

各内核怎么用：

- 星绽原生把页帧分成「无类型」（用户页、DMA 缓冲、页缓存，只许用 `VmReader`/`VmWriter` 碰）和「有类型」两种。无类型页帧停在第一层；slab 页、页表页、页帧元数据数组、CPU 本地存储块在第二层；堆对象在第三层。
- DragonOS 不区分，页帧一分出来就是 Rust 内存，所以 `alloc_pages` 之后立刻 `pool_born`。
- Tock、BlueOS 没有页帧层，块由机器描述给出。

**精度上的代价**：slab 页整块是一个分配，对象的边界靠 `object_born` 划。带来源的指针照样被对象边界管住，越界和释放后使用照报。漏掉的只有一种：用整数地址（不带来源）从一个对象的起始处越过它的末尾、但还落在同一块里的访问，会算到块头上，不报。

## 内核之外的访问者
r[iface.external]

设备和用户程序会读写内核内存，但不是内核里的 Rust 代码。规则如下（实现见 [`dma.rs`][dma-rs]）。

**设备（DMA）**

- 设备只能碰内核用 `dma_map` 交出、且方向相符的内存，从第一次访问起就查；碰到范围之外或方向不符即报 UB。交出时暴露 `ptr` 的来源，设备之后按物理地址访问。
- 所有会访问内存的设备合起来是数据竞争检测里的一方，和每个线程分开；它们的读写按普通（非原子）访问记。
- 内核到设备的同步点：交出内存；写这类设备的寄存器（提交请求）。
- 设备到内核的同步点：收回内存；读这类设备的寄存器；CPU 收到任何一次中断。
- 内核对已交出内存做 volatile 或原子访问，访问前后各和设备同步一次，所以这两种访问不和设备算竞争。内核对已交出内存做普通读写、中间又没有上面任何一个同步点，报数据竞争。
- 同步点比真机多（设备在发出中断之后还可能继续工作，一个设备的中断也不代表别的设备做完了），后果只会是漏报，不会误报。裸页帧上的访问不查竞争。

**用户程序**

- 用户程序的一步读写，记在调用 `user_step` 的那个内核线程名下，但算另一类访问：「Rust 之外的访问」，规则相当于逐字节的 Relaxed 原子访问。
- 和内核未同步的普通读写撞上，报数据竞争（报错里写 `read/write by a user program`）；和内核的原子访问、和别的用户程序的访问，不算竞争，宽度不同也不算。
- 不给用户程序设独立的一方：四个内核里用户程序都在某个内核线程的上下文里运行，它和内核的先后关系就是那个线程的先后关系。把所有用户程序合成一方，会经它把各线程互相同步，盖掉内核线程之间真正的竞争。

**整块操作**

- `fault` 非空的 `copy`/`fill` 代表带异常表的汇编例程（访问用户内存），源、目的两侧都按「Rust 之外的访问」记（报错里写 `read/write that may fault`）。
- `fault` 为空的调用代表内核自己的 `memcpy`/`memset`，按普通访问查。

**局限**

- 值不精确：内核原子读和用户写并发时，真机上可能读到撕裂的值，KMiri 只会读到写之前或之后的完整值。
- 用户内存落在没登记成块的裸页帧上时，两侧都不查，内核普通读写和用户写之间的真竞争会漏。DragonOS 每次分页都登记，其余内核还没逐个核。

## 中断注入
r[iface.irq-injection]

机器模型照真机发中断：本地 APIC 或 CLINT 的定时器到期、设备完成请求、核间中断。机器描述的 `[irq]` 另有几种注入方式（字段见 [`config_toml.rs`][config-irq]），四个内核都能用：

- **计数单位**。默认 `unit = "basic_block"` 按 MIR 基本块计数。设为 `"statement"` 时按 MIR 语句和 terminator 计数，允许在基本块中间投递。下列字段名仍保留 `basic_blocks`。
- **计数注入**。`tick_interval_basic_blocks` 指定周期，`inject_at_basic_blocks` 指定计数，`random_injection_rate` 指定概率。默认让本地定时器提前到期，虚拟时间同步拨到到期时刻。为避免干扰校准，该 CPU 要先收到一次自然定时中断。停用或屏蔽的定时器不会被催发。
- **随机向量**。配置非空 `random_vectors` 时，单独命中的随机注入从列表均匀选择向量，不依赖首次定时中断。若同时命中周期或固定计数，优先走本地定时器路径。
- **定点注入** `[[irq.inject]]`：在指定函数、基本块、语句或 terminator 前，按中断已开启时的有效到达次数投递。处理程序内重新开中断后也可命中。默认（`mode = "raise"`）在该点挂起一个向量，不写向量就是本地定时器在该点到期；`mode = "hold"` 暂缓投递机器产生的指定向量，只有目标 CPU 上已有该向量挂起时才计入到达次数。超过 `max_hold_steps` 会解除暂缓。

<details>
<summary>源代码</summary>

- 原语的实现：[`foreign_items.rs`][fi]，按组：[中断与停机][fi-irq]、[中断入口][fi-irq-entry]、[引导信息][fi-boot]、[用户程序][fi-user-step]、[寄存器与 CPU 号][fi-cpu-reg]、[启动从核][fi-start-cpu]、[`jump`][fi-jump]、[上下文][fi-context]、[页帧][fi-pages]、[对象与虚拟连续对象][fi-object]、[块][fi-pool]、[DMA][fi-dma]、[原地扩缩][fi-realloc]、[页表根与快表][fi-pt]、[链接段拷贝][fi-link-copy]、[端口][fi-port]、[整块操作][fi-bulk]、[半主机][fi-semihosting]。
- 块与对象的记账：[`kernel_object.rs`][kernel-object]。
- 设备访问与 DMA 规则：[`dma.rs`][dma-rs]。
- 各内核的 arch 层：[星绽][ast-arch]、[DragonOS][dos-arch]、[Tock][tock-arch]、[BlueOS][bos-arch]；BlueOS 的分配器通知：[`notify.rs`][bos-notify]。

</details>

[kmiri]: https://github.com/KMiri-rs/KMiri/tree/4fd57508a4be87eb84c93a83fd48ec03a07d0e46
[ast]: https://github.com/KMiri-rs/asterinas/tree/c3fd7b1e301338736271bf7a169fb8fe9fbc1af9
[dos]: https://github.com/KMiri-rs/DragonOS/tree/510883739fc6018e8eb56dac49e313d4b4611df7
[tock]: https://github.com/KMiri-rs/tock/tree/e4e8aeb40d46b16384a19db34f82fe2eece5ee8f
[bos]: https://github.com/KMiri-rs/vivoblueos-kernel/tree/2f377752128a41bc155083ab28068eb2d7b9557e
[port-audit]: https://github.com/TongmingLAIC/KMiri-rs/blob/bfa65e98f89c0918e1881b49ee16a8c669c1fb11/tool/port-audit.py
[fi]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L990-L1765
[fi-semihosting]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L990-L997
[fi-irq]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L998-L1122
[fi-irq-entry]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L1123-L1144
[fi-boot]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L1178-L1228
[fi-user-step]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L1229-L1272
[fi-cpu-reg]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L1273-L1323
[fi-start-cpu]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L1324-L1362
[fi-jump]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L1363-L1431
[fi-context]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L1432-L1488
[fi-pages]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L1489-L1514
[fi-object]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L1515-L1551
[fi-pool]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L1552-L1571
[fi-dma]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L1572-L1585
[fi-realloc]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L1586-L1601
[fi-pt]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L1602-L1626
[fi-link-copy]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L1627-L1645
[fi-port]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L1646-L1695
[fi-bulk]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/foreign_items.rs#L1696-L1765
[kernel-object]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/alloc_addresses/kernel_object.rs
[dma-rs]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/dma.rs#L1-L42
[config-irq]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/config_toml.rs#L600-L700
[ast-arch]: https://github.com/KMiri-rs/asterinas/tree/c3fd7b1e301338736271bf7a169fb8fe9fbc1af9/ostd/src/arch/miri
[dos-arch]: https://github.com/KMiri-rs/DragonOS/blob/510883739fc6018e8eb56dac49e313d4b4611df7/kernel/src/arch/kmiri/kmiri.rs
[tock-arch]: https://github.com/KMiri-rs/tock/blob/e4e8aeb40d46b16384a19db34f82fe2eece5ee8f/arch/kmiri/src/machine.rs
[bos-arch]: https://github.com/KMiri-rs/vivoblueos-kernel/blob/2f377752128a41bc155083ab28068eb2d7b9557e/kernel/kernel/src/arch/kmiri/mod.rs
[bos-notify]: https://github.com/KMiri-rs/vivoblueos-kernel/blob/2f377752128a41bc155083ab28068eb2d7b9557e/kernel/kernel/src/allocator/notify.rs
[semi]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/semihosting.rs
