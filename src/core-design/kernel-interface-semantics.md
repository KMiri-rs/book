# 原语与机器描述的语义

本章是[内核接口](kernel-interface.md)的细则：35 个原语各是什么意思、机器描述怎么写、报错怎么读、有哪些局限。写移植层时查这里；想先知道接口的总体样子和谁用了什么，看前一章。

正文省略原语的 `kern_miri_` 前缀，带前缀的完整签名在[最后](#r-ifs.signatures)。行为按 KMiri [313f646][kmiri] 的代码核对，[时间与中断注入](#r-ifs.config.irq)和[快照](#r-ifs.config.snapshot)两节按 [16ab81b][kmiri-16ab] 核对；四个内核的版本见前一章。

## 报错
r[ifs.errors]

| 标题 | 意思 | 内核有没有错 | 该怎么办 |
|---|---|---|---|
| `Undefined Behavior` | 违反了 Rust 的规则。Miri 自己的检查，加上分配器和上下文的几条（二次释放、交出重叠或没对齐的对象、切到栈已被收回的上下文） | 有 | 改内核 |
| `machine rule violation (frame)` | 违反了机器的规则：哪些内存能用、归谁、里面有没有内容。例如交出一个已经交出的页帧、归还没有交出的块、volatile 读写既没有内存也没有设备的地址 | 有 | 改内核；刚接入时先查记账的钩子有没有漏调 |
| `machine rule violation (translation)` | 页帧归还以后，CPU 还经旧的翻译碰到了它 | 有 | 归还之前先冲刷 |
| `machine rule violation (dma)` | 设备碰了内核没有交给它的内存，或者交出、收回本身不对（见[DMA](#r-ifs.dma)） | 有 | 改内核；刚接入时先查 `dma_map` 有没有漏调 |
| `user program error` | [用户程序](#r-ifs.user.rust)自己错了：断言没过、恐慌、自己的 UB、碰了内核的内存、调了只给内核用的原语 | 说明不了。断言没过时，可能是内核返回了不对的结果 | 对照原生运行，看是程序写错还是内核答错 |
| `abnormal termination` | 原语用错了 | 说明不了，错在移植层或机器描述 | 改移植层 |
| `unsupported operation` | KMiri 没有模型的情况 | 说明不了 | 换一种走法，或者给 KMiri 加上这个功能 |

**`Undefined Behavior` 和 `machine rule violation` 怎么分**：Rust 的规则管到的归前者，管不到、要由机器回答的归后者。标准库写明，`read_volatile` 可以访问 Rust 分配之外的内存，前提是目标硬件上这次读有定义；硬件上有没有定义，由机器回答。所以同一个没有内存的地址，volatile 读写报 `machine rule violation (frame)`，普通读写和引用报 `Undefined Behavior`。

**未初始化的内存也按这条分。** 页帧交出来、还没有成为块的时候，不是 Rust 的分配。直接从那里读没写过的字节（volatile 读、原子读），报 `machine rule violation (frame)`：机器的规则是，页帧里没写过的内容不能用，那是上一个使用者留下的。成为块和对象以后，或者用 `copy` 搬进 Rust 的内存以后，再读没写过的字节，报 `Undefined Behavior`。

**切到栈已被收回的上下文，为什么算 UB**：它接着执行，必然访问自己的局部变量，而那些变量已经释放了。KMiri 在切换的那一刻就报，不等它真的访问。收回一个正在 CPU 上运行的上下文的栈，道理相同。

几种都立即结束运行，KMiri 的进程退出码是 1，要靠标题区分。内核自己 `power_off(code)` 时退出码是 `code`；101 是 KMiri 自己崩溃。

凡是参数里有 CPU 号的原语（`ipi_send`、`start_cpu`），号码不小于 CPU 数都报用法错，下文不再重复。

## 时间与中断
r[ifs.time-irq]

开机时的状态：

| 对象 | 初始状态 |
|---|---|
| 时间 | 0 |
| 每个 CPU 的中断总开关 | 关（0 号 CPU 也关） |
| 每个 CPU 的定时器 | `u64::MAX`，即关 |
| 每个 CPU 的核间中断 | 没有挂起 |
| 每条设备线 | 屏蔽；送 0 号 CPU；不在处理中 |
| 中断入口 | 没登记 |

### 时间 `time_now() -> u64`
r[ifs.time]

开机以来的虚拟时间，纳秒。整台机器一个时钟，只增不减。任一 CPU 每执行一个基本块，加上机器描述里的 `nanos_per_basic_block`；所有 CPU 都停着时直接跳到下一个事件。没有墙上时钟。

### 定时器 `timer_set(deadline: u64)`
r[ifs.timer]

- 设**本 CPU** 的定时器，绝对时间，纳秒。再调一次覆盖上一次；`u64::MAX` 表示取消。
- `now >= deadline` 期间，本 CPU 的定时器中断**一直挂起**，直到改设更晚的时间。所以处理函数里必须重设或取消，否则一开中断就又进来。
- `deadline` 已经过去：立刻挂起，不报错。没有周期模式。

### 核间中断 `ipi_send(cpu)`
r[ifs.ipi]

- 不带类型。投递时自动清掉挂起，不用应答；投递前重复发送合并成一次。可以发给自己。
- 发给还没启动的 CPU：挂着，它启动并开中断后投递。发给已经 `cpu_stop` 的：没有效果。
- 发送者此前做的事，先于接收者的处理函数；合并的几次发送，每个发送者都算。
- 要区分类型的内核在移植层放每 CPU 位图：发送方先用原子操作置位、再发；接收方在处理函数里原子地取走并清零。

### 设备中断线
r[ifs.irq-line]

线号是[启动信息表](#r-ifs.boot-info)里设备那一条给出的。一条线**有效**，指接在上面的设备的「中断状态」寄存器不为 0；驱动写设备的应答寄存器把它清掉，线就无效，还没投递的随之取消。

一条线能投递，要同时满足：有效、没屏蔽、不在处理中、0 号 CPU 开着中断。投递后进入「处理中」。

**限制：设备中断固定送 0 号 CPU，内核不能改。** 四个内核现在都是这样用。内核有「设置中断送到哪个 CPU」这种接口的，收到别的 CPU 要返回错误，不要当作成功。

- `irq_line_ack(line)`：结束「处理中」。线仍有效就再投递一次。不在处理中时调用没有效果。任何 CPU 都可以应答；屏蔽着也可以。
- `irq_line_set_masked(line, masked)`：只挡投递，不改「有效」和「处理中」。
- 线号上没有设备：两个都接受，没有效果（内核启动时常把所有线扫一遍）。`[irq] trace` 打开时会打印一行。

按电平处理带来两点，写驱动对接时要知道：

- **不清设备状态就会反复进中断。** 内核应答了线、但没清设备的中断状态，处理函数一返回就再进来，被打断的代码走不下去（自测 `irq-line-status-not-cleared`）。PLIC 规范 1.0.0「Interrupt Gateways」这样规定，QEMU 的 x86 IOAPIC 也这样做（`ioapic_eoi_broadcast`；它连续重投 10000 次后会停 10 毫秒，KMiri 不停）。QEMU 的 RISC-V PLIC（`hw/intc/sifive_plic.c`）不同：只在设备每次发出信号时登记一次，应答时不看线是否还有效。这是 QEMU 的 PLIC 和规范不一致的已知问题，上游有[记录](https://gitlab.com/qemu-project/qemu/-/issues/5058)（2026-12-02 报，写作时仍未解决）。所以不清状态的驱动在 QEMU 的 RISC-V 机器上不出事，在 KMiri 下会卡住。实例：DragonOS 的 virtio 控制台驱动不清状态，原生 RISC-V 能启动，KMiri 下启动卡住，移植分支给驱动补上了这一步。KMiri 的设备中断线按电平处理，以硬件规范为准，不照 QEMU 的 PLIC 改。
- **设备状态先清掉，中断就不来了。** CPU 关着中断时设备拉高了线、驱动又先清了状态，KMiri 取消这次投递。真控制器（PLIC 规范和 QEMU 都是；x86 是本地 APIC）这时已经登记了请求，仍会投递，处理函数进来发现没事可做。KMiri 走不到「空来一次中断」这种情形，只会漏报，不会误报。

### 总开关和中断入口
r[ifs.irq-entry]

- `irq_enable()`、`irq_disable()`、`irq_is_enabled()`：本 CPU 的中断总开关。
- `register_irq_entry(entry: fn(kind: u32, line: u32))`：登记打断内核代码的中断的入口。打断用户程序的中断不走这里，由 [`user_step`](#r-ifs.user.irq) 直接返回。整台机器一个入口，只能登记一次，再登记报用法错。`kind`：0 定时器、1 核间中断、2 设备线（只有它的 `line` 有意义，其余为 0）。
- KMiri 在被打断的上下文里调入口。进入时本 CPU 中断已关，返回时恢复为开。处理函数里自己开中断，就可能嵌套。
- 同时有几个能投递时的次序：核间中断、定时器、设备线按线号从小到大。
- 有中断该投递而入口还没登记：报用法错。
- 投递时机：按机器的规则，中断开着时，任何两条语句之间都可能来中断。KMiri 默认只在基本块开头投递，是为了省时间；要每条语句之前都可能投递，写 `[irq] unit = "statement"`；`[[irq.inject]]` 指定的程序点也精确到语句（见[时间与中断注入](#r-ifs.config.irq)）。
- 处理函数里可以 `context_switch` 走（中断返回时抢占）。
- 入口是 panic 展开的尽头：处理函数自己内部的 `catch_unwind` 照常接得住；没人接时 `_Unwind_RaiseException` 返回 `END_OF_STACK`、什么都不展开，由内核自己的 panic 流程收尾，和真机上展开走到汇编入口就停一样。

**入口里不当场处理的写法要小心。** 入口只记下来源就返回、以后再处理时，入口一返回中断又打开，定时器还挂着，同一次到期就会投递两次。两种办法选一种：入口里先 `timer_set(u64::MAX)`，处理时再设下一次；或者处理之前一直关着中断。设备线同理：没应答之前不会重投，所以不要在处理之前就应答。

### 停机 `wait_for_interrupt(enable_irq: bool)`
r[ifs.wait]

本 CPU 停下，直到有送往它的中断挂起：定时器到期、有核间中断、或一条目标是它的线有效、没屏蔽且不在处理中。**不看总开关**；调用时已经有挂起的，立即返回。

- `true`：开中断和停下是不可分的一步；醒来后先投递，再返回。
- `false`：不动总开关；中断关着时醒来不投递，等内核开中断后再投递。
- 在中断处理函数里调用：报用法错。
- 内核出错后的「关中断、停机」循环不要用它（定时器还挂着时会空转），用 `cpu_stop`。

所有已启动的 CPU 都停着时：

1. 有将来的事件（没停死的 CPU 的定时器、设备完成时间、键盘或控制台的下一次输入、用户程序 `run` 步的终点）：时间跳到最近的一个，继续。
2. 没有，或全部是 `cpu_stop`：结束运行，报 `all started CPUs are halted and no interrupt can wake them`，退出码 1。
3. 有事件但虚拟时间过了 1 小时仍没唤醒任何 CPU：按第 2 条处理。

## CPU 与上下文切换
r[ifs.cpu-context]

### CPU
r[ifs.cpu]

- `current_cpu() -> usize`：本 CPU 号，从 0 到 CPU 数减 1。每 CPU 数据的基址由移植层用它作下标去取（静态数组）。
- `start_cpu(cpu, func, arg, stack_end, stack_size)`：启动一个还没启动的 CPU，从 `func(arg)` 开始，栈是 `stack_end` 往下 `stack_size` 字节；中断关着，继承调用者的页表根。调用者此前做的事对它都可见。已经启动的报用法错。
- `cpu_stop() -> !`：本 CPU 永久停下，任何中断都不再唤醒。处理函数里也可以调。

### 内核执行上下文
r[ifs.context]

一个上下文是一条有自己的栈的内核执行流（一个内核任务）。原生保存在寄存器帧里的东西由 KMiri 保管，内核只存一个号。

- `context_create(func, arg, stack_end, stack_size) -> usize`：新建一个上下文并返回它的号；第一次切过去时从 `func(arg)` 开始。
  - 栈的起点绕过地址 0：报 UB。
  - 这段内存上原来还有别的上下文的栈：那个上下文结束。
- `context_switch(id)`：保存当前上下文，切到 `id`。
  - 目标的栈所在内存已经释放或另作他用：报 UB。
  - `id` 不是一个活着的内核上下文：报用法错。
  - 同一个 CPU 上，切换前做的事先于切换后做的事。
- 没有「退出」原语：栈所在的内存归还时（`object_died`、`pool_died`、`dealloc_pages`），栈在上面的上下文随之结束，它的局部变量一起释放。那个上下文正在某个 CPU 上运行：报 UB。
- 局部变量放在该上下文自己的栈范围里，所以内核可以用「取一个局部变量的地址」代替读栈指针。

### `jump(pc, regs, nregs) -> !`
r[ifs.jump]

从一个保存下来的程序位置继续，用来返回到被打断或尚未开始的内核代码。KMiri 调用地址 `pc` 处的函数，它声明了几个参数，就从 `regs` 起的 `nregs` 个机器字里依次取几个；装着地址的字按「整数转指针」变成指针。

- 函数的参数比 `nregs` 多、参数放不进一个机器字、或函数有返回值：报不支持。
- 从那个函数返回：报 UB（没有返回地址）。

## 启动信息、控制台、关机
r[ifs.boot]

### 启动信息表
r[ifs.boot-info]

KMiri 调 `miri_start(argc, argv)` 启动内核。`argv` 以空指针结尾，它后面那一个指针 `argv[argc + 1]` 指向启动信息表，和 Linux 给程序传辅助向量的位置一样。表放在 KMiri 自己的内存里，不占内核的物理内存；一直有效，内核去写会报错。

表由机器字（`usize`）组成：

| 第几个字 | 内容 |
|---|---|
| 0 | 版本，现在是 1 |
| 1 | 整张表的字节数 |
| 2 | CPU 数，即 `[smp] num_cpus`；0 号 CPU 正在运行 |
| 3 | 标志。第 0 位：设备访问内存要经过地址转换（IOMMU）。其余位为 0 |
| 4、5 | 内存图：指针、条数 |
| 6、7 | 设备：指针、条数 |
| 8、9 | 命令行：指针（没有就是空）、长度。后面跟一个 NUL，不计入长度 |
| 10、11 | 初始内存盘：物理地址（没有就是 0）、长度。放在内存图的保留区里，整页 |
| 12 | 控制台寄存器的指针，见[控制台](#r-ifs.console) |
| 13 | 0 号 CPU 启动时页表根的物理地址，没有页表就是 0 |

- 内存图每条三个字：物理起点、长度、种类（1 可用内存，2 固件保留）。内容来自 `[[memory_map]]`；不写就用默认图（可用、空洞、保留、可用，最高处一小段保留给 KMiri 自己）。总内存之内没写到的范围是空洞，碰了就报「那里没有内存」。
- 设备每条三个字：寄存器窗口的物理地址、长度（都是 0x200）、中断线号。都是 virtio-mmio 设备，按基址从小到大排。空插槽也列出来：驱动照常读设备号，读到 0 就跳过。KMiri 不生成设备树和 ACPI 表，只认设备树的内核由移植层拿这张表拼一棵。

### 控制台
r[ifs.console]

启动信息表第 12 个字指向控制台的发送寄存器，像一个永远准备好的串口：内核用 volatile 写一个字节，它就出现在 KMiri 的标准输出。一次只能写一个字节，别的访问报错。指针一直有效，和内核映射了什么无关，所以从第一步到 panic 都能用。

两个 CPU 同时输出时，行可能交错。输出的文字也算「控制台显示过」，会触发键盘和控制台输入的 `after`（见[设备](#r-ifs.config.device)）。

### `power_off(code: u32) -> !`
r[ifs.power-off]

结束整台机器，`code` 成为 KMiri 的进程退出码。`code > 255` 报用法错（操作系统只留低 8 位，256 会变成 0，失败看起来像成功）。约定 0 正常；不要用 1 和 101（见「[报错](#r-ifs.errors)」一节）；内核自报失败用 2。

## 设备与 DMA
r[ifs.device]

### 设备寄存器
r[ifs.mmio]

内核照原样做 volatile 读写。地址按当前页表翻译（没有页表就是物理地址），落在设备窗口里就交给设备。

- 对设备窗口做普通（非 volatile）读写、宽度或位置不是设备有的寄存器：报错。
- 既没有内存也没有设备的地址：volatile 读写报 `machine rule violation (frame)`，两种编译目标一样。
- 设备只有 virtio 一族：块设备、控制台、网卡、随机数、显卡、键盘，加空插槽。寄存器行为和对请求的答复以 QEMU 为准，逐项对照的程序在解释器仓 [`dev/qemu-reference`][qemu-ref]。
- 队列、MMIO 寄存器和控制台用 rust-vmm 的库；其余设备自己写。块设备的请求处理原来也用 rust-vmm 的库，现在自己写：那个库假定请求的头和状态各占一个描述符，而规范（VIRTIO 1.3，2.7.4.1）允许任意拆法。块设备和真 QEMU 对照 153 个值，全同。
- 块设备提供 `FLUSH` 特性，刷盘什么都不用做，回成功。没提供 QEMU 默认有的 `DISCARD`、`WRITE_ZEROES`、`CONFIG_WCE` 等特性，完整列表和其余有意不同的地方见该目录的 README。

### DMA
r[ifs.dma]

内核把内存交给设备时登记「设备地址 `daddr` 起 `len` 字节 → `ptr` 起 `len` 字节」；设备按设备地址访问。

`dma_map(daddr, ptr, len, dir)`：

- `dir`：0 设备只读，1 设备只写，2 都可以；别的值报用法错。`len = 0` 没有效果。
- `ptr` 是内核虚拟地址；背后的物理页在这时按页表查好，不经快表。同时暴露 `ptr` 的来源，此后设备才能按地址碰到它。那段里有没映射的页、或地址绕回：报违反 DMA 规则。

`dma_unmap(daddr, len)`：必须和一条还在的登记完全相同，否则报 `machine rule violation (dma)`；有几条相同的，去掉最后登记的那条。

机器有没有地址转换由 `dma_translation` 决定，默认没有：

| | 没有地址转换（默认） | 有地址转换 |
|---|---|---|
| `daddr` 是什么 | 物理地址；和 `ptr` 起点的物理地址不同报用法错 | 内核自己分配的设备地址 |
| 设备的一次访问怎么查（两条都查） | ① 按普通内存访问查：写只读内存、数据竞争、别名等照常报 UB；② 再查是否全部交出、方向是否相符，不符报 `machine rule violation (dma)` | ① 按设备地址查登记，有一个字节没登记或方向不符：报 `machine rule violation (dma)`，内存一个字节都不碰；② 查到了就按普通内存访问查 |
| 落到内存之外 | 报不支持 | 不会发生 |
| 重复登记 | 允许，方向取并集 | 背后是同一块内存就允许，方向取并集；是不同内存报用法错 |

- 两条检查各有依据：
  - **按普通内存访问查**：依据是 Rust 规则（写只读内存、越界、释放后使用、别名、数据竞争）。违反的是语言级 UB。
  - **按登记查**：依据是 DMA 自己的交接规则：设备只能碰内核交出、方向相符、还没收回的内存。违反说明内核没管好设备能碰的内存，但 Rust 没有规定这件事，不是 Rust 定义的 UB，所以报告单列一类（见[报错](#r-ifs.errors)）。
- 没交出的内存在第 ① 步就报错时，报告里附一句「内核没有把这段内存交给设备」。
- 一次访问可以跨几条首尾相接的登记。
- 有转换的机器上，设备会提供 virtio 的 `ACCESS_PLATFORM` 特性，驱动不接受就不认 `FEATURES_OK`。

## 内存记账
r[ifs.memory]

### 三层
r[ifs.memory.layers]

内核自己的分配器原样运行。KMiri 只在分配器的边界上收通知，知道哪段内存现在是什么：

| 层 | 怎么来 | 内核能怎么碰 | 查什么 |
|---|---|---|---|
| 页帧（裸内存） | `alloc_pages` | 只能用 volatile 读写和「[整块拷贝](#r-ifs.bulk)」一节的三个原语；不是 Rust 分配，不能建引用 | 是否初始化、重复分配、重复释放、释放后使用；不查竞争和别名 |
| 块（Rust 分配） | 在裸页帧上 `pool_born`；没有页帧层的内核用机器描述里的 `[[pool]]` | 任何 Rust 访问 | Miri 的全部检查，边界是整块 |
| 对象 | 在块里 `object_born`；也可以直接在裸页帧上，从页边界起 | 任何 Rust 访问 | 同上，边界是对象自己：越界、释放后使用、二次释放、布局不符 |

一个地址归最里层活着的那个：先看局部变量，再看对象，最后才是块。

页帧的状态：

```
未使用 --alloc_pages--> 裸内存 --pool_born--> 块
   ^                     |  ^                 |
   +----dealloc_pages----+  +----pool_died----+
   +---------------dealloc_pages--------------+
```

各内核怎么用：

- 星绽原生就分「无类型」页帧（用户页、DMA 缓冲、页缓存）和「有类型」两种。前者停在第一层；slab 页、页表页、页帧元数据数组、每 CPU 存储、任务栈在第二层；堆对象和每个元数据槽在第三层。
- Tock、BlueOS 没有页帧层，块由 `[[pool]]` 给出，只报对象。
- DragonOS 不分「无类型」和「有类型」：页分配器每交出一块，移植层都先 `alloc_pages` 再 `pool_born`（在[钩子](kernel-interface.md#r-iface.porting.hooks) `frames_allocated` 里），归还时先 `pool_died` 再 `dealloc_pages`（在 `frames_freed` 里），没有页帧停在第一层。slab 从这些块里分对象，在第三层报；vmalloc 的内存也用 `pool_born`，它的页帧不连续（见[块](#r-ifs.memory.block)）。

### 页帧 `alloc_pages(paddr, count)`、`dealloc_pages(paddr, count)`
r[ifs.memory.pages]

按物理地址，`count` 是 4 KiB 页的个数。

- 交出的页必须是「未使用」，否则报 `machine rule violation (frame)`；交出后是未初始化的裸内存。落在空洞或保留区的页跳过，第一次访问它们时报「那里没有内存」。
- 归还时，页上还活着的块、对象、上下文的栈一起结束，之后再碰就是释放后使用；这本身不报错。归还「未使用」的页：报 `machine rule violation (frame)`。
- 页还映射在一个页帧不连续的块里（见[块](#r-ifs.memory.block)）：报 `machine rule violation (frame)`。

### 块 `pool_born(ptr, size, align)`、`pool_died(ptr, size)`
r[ifs.memory.block]

`pool_born`：下层分配器交出 `ptr` 起 `size` 字节，从现在起是一个 Rust 分配。

- KMiri 按页表逐页找到 `ptr` 起的页帧。页帧连着、又都不在别的块里，就是普通的块：必须是整页、每一页都是裸内存，否则报错；块继承页帧原有的字节和初始化状态（先清零再调 `pool_born` 的页读出来是 0）；此后裸内存操作不再能绕过块改它。
- 页帧不连着，或者已经属于另一个地址上的块（例如页分配器交出时按线性映射登记过的），就是**页帧不连续的块**，`vmalloc` 就是这样用的：
  - 它活着时，从它的地址或从别的映射碰同一个页帧，都算碰它；结束时内容交还给各页帧。
  - 里面照样可以交出对象，对象可以跨过两个不连着的页帧。
  - 有页没映射、结束时页表映射的已不是原来的页帧：报 `machine rule violation (frame)`。
  - 不支持：只归还它的一部分、在里面扩缩对象、把线程的栈放在里面、同一个页帧同时在两个这样的块里；宿主机不能把同一段内存映射两次。
- **堆往后接一段**，就对新接的那段单独调一次。对象可以跨在两段的接缝上；其中任何一段先归还，它就跟着结束。用前一段的指针做 `add` 越过接缝会报越界，用整数算地址不报。
- 同一个虚拟地址上和活着的块重叠：报 `machine rule violation (frame)`。没对齐：报 UB。同一块内存换个虚拟地址再登记一次不算重叠。`size = 0` 报不支持。
- 块从这一刻起才存在：别的 CPU 未同步地碰它，算数据竞争。

`pool_died`：`ptr` 起 `size` 字节归还。可以是一整块、一块的一部分，或一次几块；每个字节都必须在活着的块里，否则报 `machine rule violation (frame)`。里面还活着的对象和上下文随之结束。剩下的部分继续有效。不调也行：页帧归还时块自动结束。

### 对象 `object_born`、`object_died`
r[ifs.memory.object]

`object_born`：在分配器返回之后调。KMiri 在那里建一个正好 `size` 字节、未初始化的分配，返回指向它的指针；内核把**返回的指针**交给调用者。允许 `size = 0`。

`object_died(ptr, size, align)`：在归还给分配器之前调。对象结束，它盖住的字节变回未初始化。返回的指针只带地址，给分配器用来碰空闲块。

`size`、`align` 是归还的人给出的布局，和交出时不同就报 UB。Rust 的 `GlobalAlloc::dealloc` 规定两次的布局必须相同，直接传它收到的布局。归还的人不知道布局时（例如 C 的 `free`），两个都填 `usize::MAX`，移植层里给它起名 `LAYOUT_UNKNOWN`，这时不查布局。只填一个「不知道」是用法错；0 不表示「不知道」，照样比较。

报 UB 的情况：

| 时候 | 情况 |
|---|---|
| 交出 | 没对齐、和活着的对象重叠 |
| 归还 | 布局和交出时不同、不是活着的对象（已归还过，或从没分配过）、指向对象中间、指针是同一地址上更早那个对象的 |

交出的对象不在内存里、不在任何块里或伸出了块，报 `machine rule violation (frame)`：对象只能建在块里，或者直接建在裸页帧上。

有页表的机器上，交出的内存既不在块里、也不是从页边界起的裸页帧：报不支持。

块里从对象起点开始、又长过对象末尾、但没出块的按地址访问，算到块头上，不报：分配器把自己的记录放在页头、又从页头切对象时需要这样。带来源的指针不受影响，越过对象末尾照报。

**局限：这样的访问看到的是块自己的那份记录，不是里面对象的。** 初始化状态、指针来源和竞争检查用的访问记录，块和对象各记各的。所以内核按地址整块搬走一个里面还有活对象的块时，搬到的字节是对的，但会被当成没有初始化，之后读它会误报；别的 CPU 没有同步就写了其中的对象，搬的时候也不报竞争。四个内核都没有这么用的。每 CPU 变量的初值拷贝要用 `link_section_copy`，它逐个变量拷，没有这个问题。

### 扩缩 `object_realloc_begin`、`object_realloc_end`
r[ifs.memory.realloc]

给自带原地扩缩的分配器用，夹在它的 `realloc` 两边，由同一个执行上下文先后调用。中间这段时间旧对象不参与按地址查找，分配器通过块看到对象的内容。`end` 里 `new` 非空：旧对象结束，新对象保留前 `min(旧, 新)` 字节的内容、初始化状态和指针来源，返回新指针；`new` 为空表示失败，旧对象照旧，返回空指针。只有块里的对象能扩缩。

**`end` 之前，旧块可能已经是别人的了。** 分配器搬走对象时，在 `realloc` 里面就放掉了旧块（原地缩小时放掉尾部），这时锁也放了；另一个 CPU、或者打断它的中断处理函数，可以抢在 `end` 之前分到这块内存。KMiri 这样处理：

- 旧块（或它的一部分）被重新分出去的那一刻，旧对象就结束，内容状态另存一份留给 `end`。此后：
  - 新主人经自己的指针、或者按地址读写，访问的是新主人的对象，不报。
  - 经旧指针访问，报释放后使用。
  - 栈放在被分出去的那部分里的线程随之结束。
- `end` 时再判旧块当时能不能分出去：对象已经搬走，或者缩小后不再盖着那部分，就合法；`realloc` 失败（对象还在旧块里），或者新块仍盖着被分出去的部分，报 UB「分配器在扩缩期间把对象所在的内存分给了别人」。即使那个新主人已经先释放了，也报。
- 没有人分到旧块时，旧对象到 `end` 才结束。别的线程这段时间里经旧指针访问，靠数据竞争检查发现（它和 `end` 的释放之间没有同步）；两边有同步的则漏报。
- `end` 一直不来：做扩缩的线程被杀（它的栈被释放），旧对象当场结束，记录删掉，旧块以后照常分配；内核 panic 后关机，记录随程序结束丢弃，不报；panic 后那个 CPU 停住、别的 CPU 继续跑，记录留着，旧块照常可以再分出去，不报错。

### 链接段 `link_section_copy(name, name_len, dst)`
r[ifs.memory.link-section]

把一个链接段整段拷到 `dst`（页边界、物理连续的裸页帧），段里每个静态变量在副本里各是一个分配，所以从一个变量写到盖住下一个会报越界。原生用一次 `memcpy`；那样副本里就没有变量的边界，内核自己也说不出边界在哪，只有链接器知道。用来给每个从核准备一份每 CPU 变量。现在只认段名 `.cpu_local`，别的报不支持。

按数组读链接段（测试列表、初始化函数列表）不用原语，在机器描述里写 `[[link_section]]`。

## 页表与快表
r[ifs.page-table]

### 页表根
r[ifs.page-table.root]

`set_root_page_table(paddr)`：设本 CPU 的页表根，物理地址，写入即切换地址空间。写入**不冲刷快表**，要不要冲刷由移植层按需做。只在有页表的机器上有意义（`page_table = true`，默认）。

没有读页表根的原语：移植层给每个 CPU 记一份。0 号 CPU 的初值在[启动信息表](#r-ifs.boot-info)里；从核继承启动者的根，由启动者在 `start_cpu` 之前替它记好。换根和记下来是两步，中间要关中断，否则处理函数看到的和 CPU 实际用的不一样。

### KMiri 页表格式
r[ifs.page-table.format]

四级，每张表 512 项，每项 8 字节，页 4 KiB，虚拟地址 48 位（每级 9 位，页内 12 位）。

| 位 | 含义 |
|---|---|
| 0 | 在场；为 0 时这一项什么都不映射，其余位不看 |
| 1 | 可写 |
| 2 | 用户态可访问 |
| 7 | 第 2、3 级：大页（2 MiB、1 GiB）；第 1 级：不看 |
| 8 | 全局（只影响 `tlb_flush_all`） |
| 12–51 | 下一级表或页的物理地址 |

其余位 KMiri 不看。位的位置和 x86-64 相同，这样通用的页表代码（建表、释放、冲刷次序）不用改；它正是要查的对象，所以没有做成「映射一页」这样的原语。

开机时除了页表，还有两段固定映射，页表里没有的地址落在里面时按它们翻译：内核映像和物理内存的线性映射。

### 快表
r[ifs.page-table.tlb]

机器描述里写了 `[tlb]` 才有；没写时每次都查页表，两个冲刷原语没有效果。

- `tlb_flush_addr(vaddr)`：丢掉本 CPU 快表里这一页。`tlb_flush_all(global)`：丢掉本 CPU 的全部；`global` 为 `false` 时留下全局页。只管本 CPU，跨 CPU 冲刷由内核发核间中断完成。
- 有快表时，CPU 用过的翻译一直留着，直到冲刷。经过一条页表里已经没有的旧翻译访问内存：它指的页帧在缓存之后被归还过，报 `machine rule violation (translation)`；否则每条打印一次警告。
- CPU 从不自己丢翻译。真机随时可能丢，那只会让错误更难出现。

## 整块拷贝与可缺页访问
r[ifs.bulk]

| 原语 | 做什么 |
|---|---|
| `copy(dst, src, len, fault) -> usize` | 拷贝，返回拷了多少字节；允许重叠 |
| `atomic_load_u32(ptr, fault) -> u32` | 顺序一致的原子读 |
| `atomic_cmpxchg_u32(ptr, expected, new, fault) -> u32` | 顺序一致的比较交换，返回读到的旧值 |

它们能碰任何内存：Rust 分配按普通访问检查，裸页帧按字节搬。初始化状态逐字节跟着走；指针来源只在两边都是单个 Rust 分配时跟着走，裸页帧存不下它。裸页帧只能靠这三个和 volatile 读写来碰。

没有填充的原语：从一页同样的字节拷贝，一次最多一页。

`fault` 是两个机器字的地址，写出：缺页地址；标志（0 没缺页；第 0 位有缺页，第 1 位该页在场即权限不够，第 2 位是写）。

- `fault` 为空：这次访问不该缺页（内核自己的 `memcpy`）。没映射就报错。
- `fault` 非空：代表原生那段带异常表的汇编（访问用户内存）。`copy` 停在第一个不能访问的字节，返回已完成的字节数；两个原子原语缺页时返回 0，比较交换按写查权限。内核自己处理缺页，再决定要不要重试。查权限看在场和可写两位。

内核直接用 `volatile_copy_memory`（`core::intrinsics`）的，等于 `fault` 为空的 `copy`，不用改代码。

## 用户程序 `user_step(ctx, pos, why)`
r[ifs.user]

KMiri 不解释用户程序的机器码。用户程序是一个 Rust 函数，由 KMiri 解释（见[用户程序怎么写](#r-ifs.user.rust)），或者是机器描述的 `[user]` 里依次写明的步骤（旧写法，已有程序转写完后会删除，见[机器描述](#r-ifs.config.user)）。两种写法内核看到的一样。内核原生要返回用户态的地方，移植层改调 `user_step`，拿到用户程序下一件需要内核处理的事。进程、文件、地址空间都是内核自己的对象。

在 Redox 适配分支，创建线程和进程时还要指定哪些资源共享、哪些资源需要复制。参见[用户程序的进程与线程状态](kernel-userspace.md#r-kernel-userspace.snapshot)。

机器没有寄存器。内核和机器之间只传两样东西，每个用户线程各一份，由内核保存：

```rust
/// 从哪接着跑。
#[repr(C)]
pub struct UserPosition { pub pc: usize, pub sp: usize, pub tls: usize, pub values: [usize; 4] }
/// 为什么进来。
#[repr(C)]
pub struct UserEntry { pub kind: usize, pub words: [usize; 7] }
```

- `ctx`：能区分内核各个用户上下文的任意数。
- 调用时总开关必须关着，开着报用法错；返回时也关着。用户态里中断总是开的，和总开关无关。

### 用户程序怎么写
r[ifs.user.rust]

用户程序是和内核链接在一起的 Rust 函数。KMiri 给它一个自己的栈，从内核调 `user_step` 的地方开始解释它，直到它需要内核：发系统调用、缺页，或来了中断。这时它停在原地，`user_step` 返回；内核下一次让它继续，它就从停下的地方往下走。

它用六条指令和机器打交道。这六条只给用户程序用，不算在 35 个原语里：内核调它们报 `unsupported operation`，反过来用户程序调内核的原语报 `user program error`。

| 指令 | 做什么 |
|---|---|
| `u_call(nr, args, ret)` | 发一次系统调用，六个参数，四个返回值 |
| `u_child(func, data, size)` | 为需要独立入口的子任务指定起始函数。Redox 的[原始库 fork](kernel-userspace.md#r-kernel-userspace.handoff)改用暂停点快照。`data` 当场复制，子进程拿到的是父进程这一刻的值 |
| `u_addr(func, at)` | 给函数一个用户态地址，交给内核当信号处理函数或程序入口。`at` 为 0 时由 KMiri 选地址；内核启动前指定的地址是程序的入口，程序运行中指定的是处理函数的地址；`usize::MAX` 表示内核最先启动的程序 |
| `u_load(addr, dst, len, atomic)` | 读用户内存 |
| `u_store(addr, src, len, atomic)` | 写用户内存 |
| `u_cas(addr, old, new, len)` | 用户内存上的原子比较交换 |

- **局部变量不是用户内存。** 内核只能拿到用户内存的地址，程序要先用 `mmap` 之类的系统调用申请，再用后三条指令读写。它们按用户态的权限查页表，不允许就停在这里，`user_step` 报缺页；没有页表的机器问内核。
- **线程之间**靠 `atomic` 的读写和 `u_cas` 同步，内核替它们做的事也跟着有了先后。
- **处理函数**在被打断的程序之上运行。它可以用系统调用返回（Linux 的 `rt_sigreturn`），也可以像函数一样直接返回（Tock 的回调）。
- **定点注入**：`[[irq.inject]]` 和 `[[smp.switch]]` 的函数名可以是用户程序里的函数。
- **栈**在机器描述里用 `[[memory_map]]` 留出的物理内存顶端，每个进程、线程、处理函数默认各 64 KiB（可用顶层 `user_stack_size` 指定非零整页字节数，不能超过总内存）；留得不够时报错会说明。

- **私有堆**由全局分配器用 `kern_miri_u_active` 区分内核和用户执行期间的分配。用户分配只允许所属执行流访问和释放，系统调用期间保留。跨地址空间传输仍须使用用户映射。

写程序不用直接碰这些指令：总仓的 [`user-programs/`][user-programs] 有封装好的库，程序本身全是安全 Rust，星绽和 DragonOS 的程序，同一份源码也能编成可执行文件在原生内核上跑。细节见解释器 [`kmiri_user_flow.rs`][user-flow-rs] 开头。

### 用户态里来中断
r[ifs.user.irq]

内核返回用户态时已经有中断挂起，或者程序运行时来了中断，`user_step` 就返回种类 2，`why` 里写明是哪一种。返回就等于这次投递：核间中断不再挂起，设备线进入处理中，定时器照旧一直挂着，直到内核重新设定。

- 一次只取一个，次序和打断内核时相同。其余的继续挂着，等内核开中断，或下一次返回用户态。
- 发核间中断的 CPU 先做的事、设备先做的事，都先于这次返回。
- 中断在程序的下一步之前到达，程序什么也不会丢：上一个系统调用的返回值已经交给它；内核要求换个编号重做的系统调用，回来后照样重做；已经允许、还没做的访问，回来后会再问一次。
- 机器描述里用 `user = true` 指定在用户态注入（见[时间与中断注入](#r-ifs.config.irq)）。

### 从哪接着跑 `pos`
r[ifs.user.position]

由内核设定，KMiri 往前推进。

- `pc`：每次都读，决定从哪里继续（见[`pc` 的约定](#r-ifs.user.pc)）；返回时写成现在的位置。
- `values`：内核交给程序的值。上一步是系统调用时，是它的返回值，步骤里叫 `$name`、`$name.1`……，Linux 类内核只用第一个；程序第一次运行时叫 `$start`……；内核回调进程序时，是回调的参数；内核把 `pc` 设成信号处理函数的地址时，前三个是处理函数的参数，叫 `$arg`、`$arg.1`、`$arg.2`。KMiri 不写它。
- `sp`：只在[从信号处理函数返回](#r-ifs.user.sigreturn)时由 KMiri 改。`tls`：KMiri 从不读写。

返回值和处理函数的参数用的是同一个地方。所以内核要先把被打断的系统调用的返回值存进信号帧，再写处理函数的参数。

### 为什么进来 `why`
r[ifs.user.entry]

每次返回时由 KMiri 全部写好，这一种用不到的字都是 0，不会留着上一次的内容。

| `kind` | 含义 | `words` | 移植层接着做 |
|---|---|---|---|
| 0 | 系统调用 | 编号、6 个参数 | 处理完把结果写进 `pos.values`，再调 |
| 1 | 缺页 | 地址、是否写、该页是否在场 | 处理完再调，KMiri 重做这次访问 |
| 2 | 中断 | 是哪一种、线号，和[中断入口](#r-ifs.irq-entry)的两个参数相同 | 直接调自己的处理函数，再调 |
| 3 | 问一次访问允不允许 | 地址、长度、是否写；第 4 个字留给内核答复 | 见[访问权限](#r-ifs.user.access) |

现在只有这四种。没有的：除零、断点、非法指令这类异常。以后要加，就加一个编号，结构不变。

内核也可以改 `why`。KMiri 只在两种情况下读回来：访问权限的答复，和换一个编号重做系统调用（见 [`pc` 的约定](#r-ifs.user.pc)）。

### `pc` 的约定
r[ifs.user.pc]

每一步占 16 字节地址：前 8 字节表示「还没做」，后 8 字节表示「做完了」。因系统调用返回时，`pc` 是该步起点 + 8，其余几种是起点。内核再次进入时，`pc` 落在：

- 前 8 字节：做这一步。系统调用返回后把 `pc` 退 2 或 4 字节就落在这里，等于重做。
- 后 8 字节：这步已完成，读 `values`，走下一步。`fork` 出来的子进程复制了父进程的 `pos`，也落在这里；`values[0] = 0` 且 `ctx` 不同就是子进程。
- 处理函数地址（步骤里写作 `@name`）：内核在调用信号处理函数。
- 某个程序的 `entry`：启动那个程序（首次运行或 `execve`）。
- 别的值：见过的 `ctx` 从原位置继续（Tock 的回调）；没见过的启动下一个程序。

重做时，编号和参数由 KMiri 按步骤重新给出。内核想让程序改发另一个系统调用，就把 `why` 里的编号改成那一个，例如 Linux 的 `restart_syscall`：KMiri 改发它、参数全 0，结果仍算这一步的。

**所以 `why` 要和 `pos` 一起存进信号帧、一起恢复。** 处理函数自己也会进内核，会把 `why` 换掉；不恢复，重做时就会用错编号。

### 谁判断访问权限
r[ifs.user.access]

用户程序能不能碰一处内存，有页表的机器上由页表回答，不用问内核，种类 3 不会出现。没有页表的机器上，权限在内核管的内存保护设置里，由内核回答，所以每次访问都要问。

移植层按本内核的设置判断，把 `why.words[3]` 写成 1（放行）再调；不写就是 0（不放行），KMiri 会再问一次同一个访问；要让进程出错的，不再调用即可。别的值报用法错。只有上次给这个 `ctx` 返回的是种类 3、且 `pc` 还在那一步时，KMiri 才读它。

### 从信号处理函数返回
r[ifs.user.sigreturn]

由 KMiri 完成：`sp` 加一个机器字（弹掉返回地址），接着执行恢复函数的步骤，移植层看到的下一件事就是 `rt_sigreturn`。内核建信号帧时把返回地址压在用户栈上，占一个字（x86-64 Linux 的约定）。

### 用户内存上的引用
r[ifs.user.view]

内核有时把用户地址直接当 `&[u8]` 用，而连续的用户页背后的页帧不必相连。这种访问跨页、且每页都映射给用户态时，KMiri 自己按[页帧不连续的块](#r-ifs.memory.block)的办法建一个临时对象（用户视图），到该地址空间下次返回用户态、或它的页帧归还时结束；之后再用那个引用就是释放后使用。

## 数据竞争
r[ifs.race]

内核各上下文之间照 Miri 的规则查。内核之外会碰内核内存的，按下表：

| 谁 | 算哪种访问 | 和谁会算竞争 |
|---|---|---|
| 设备（所有做 DMA 的设备合成一个主体，不是线程） | 普通（非原子）访问 | 内核未同步的普通读写 |
| 用户程序访问用户内存（步骤写法记在调 `user_step` 的那个上下文名下；Rust 写法进出用户态时和那个上下文前后相接） | 「Rust 之外的访问」，相当于逐字节的宽松原子访问 | 内核未同步的普通读写；和原子访问、别的用户程序不算 |
| `fault` 非空的 `copy` | 同上 | 同上 |
| `fault` 为空的 `copy` | 普通访问 | 照常 |
| 两个原子原语 | 原子访问 | 照常 |
| 落在裸页帧上的任何访问 | 不查 | |

用户程序不单独算一方，是有意的：四个内核里用户程序都在某个内核上下文里运行，它和内核的先后关系就是那个上下文的先后关系。把所有用户程序合成一方，会经它把各个内核上下文互相同步，盖掉它们之间真正的竞争。

内核和设备之间的同步点：

- 内核 → 设备：`dma_map`；写会做 DMA 的设备的寄存器。
- 设备 → 内核：`dma_unmap`；读这类寄存器；任何一次中断投递。
- 对已交出内存的 volatile 或原子访问：访问前先和设备同步，访问后设备再和内核同步，所以这两种访问不和设备算竞争。

内核之间的同步点：`ipi_send` → 那次投递的处理函数；`start_cpu` → 新 CPU 的第一步；`context_switch` 前 → 后（同一 CPU）。

## 机器描述 `kmiri.toml`
r[ifs.config]

相对路径都从这个文件所在目录算起。

### 内存、CPU、引导
r[ifs.config.machine]

| 项 | 含义 | 默认 |
|---|---|---|
| `total_mem_size` | 物理内存上限，字节 | 必填 |
| `page_table` | 有没有页表 | `true` |
| `kernel_code_in_linear_map` | 内核映像是否就在线性映射里（DragonOS） | `false` |
| `stack_mem_size` | KMiri 自己分配的非主线程栈 | 16 KiB |
| `cpu_local_size` | 每 CPU 链接段的大小，页的整数倍 | 64 KiB |
| `[[memory_map]]` `base` `len` `kind` | 内存图；`kind` 为 `"usable"` 或 `"reserved"` | 默认图 |
| `[smp]` `num_cpus` `switch_rate` `seed` | CPU 数；每个基本块末尾换到别的 CPU 的概率；随机种子 | 1、0.01、0 |
| `[[smp.switch]]` | 在指定程序点换 CPU（字段同 [时间与中断注入](#r-ifs.config.irq) 的程序点） | |
| `cmdline`、`[initrd] file` `base_addr` | 命令行、初始内存盘 | 没有 |
| `[tlb]` | 写了就有快表 | 没有 |
| `[layout]` 符号 = 地址 | 链接脚本里的符号 | |
| `[[link_section]]` `name` `start` `end` | 链接脚本收成数组的段 | |
| `[[pool]]` `name` `base_addr` `size` | 内核某个分配器管的内存（[内存三层](#r-ifs.memory.layers) 的块） | |
| `[[kalloc]]` `name` `base_addr` `size` `align` `file` | 一段固定位置的内存，可以预先装进一个文件的内容 | |
| `[user_preferred_symbol]` | 内核自带 `memcpy` 等函数时，用内核的那份 | |

### 时间与中断注入
r[ifs.config.irq]

```toml
[clock]
nanos_per_basic_block = 1        # 默认 1，至少 1

[irq]
unit = "basic_block"             # 下面三个计数按什么数："basic_block" 或 "statement"
tick_interval_basic_blocks = 0   # 每隔这么多让定时器提前到期一次；0 关
inject_at_basic_blocks = []      # 在这些计数处各来一次
random_injection_rate = 0.0      # 每个单位让定时器提前到期的概率
random_seed = 0
list_points = []                 # 打印这些函数里到达过的程序点，用来挑注入点
trace = false

[[irq.inject]]                   # 在指定程序点来一次中断
source = "timer"                 # "timer"（默认）、"ipi" 或线号；后两种只能配 hold
mode = "raise"                   # raise 让定时器到这一点提前到期；hold 扣住真实的中断，到这一点再放
function = "…"                   # 函数名包含它；exact = true 时要完全相同
within = "…"                     # 可选：调用栈上还要有这个函数
block = 0
statement = 0
occurrence = 1                   # 第几次到达
max_hold_steps = 1000000         # hold 最多扣多久

[[irq.inject]]                   # 在用户态来一次中断：不写 function 和 block
source = "timer"
user = true
within = "…"                     # 可选，同上
occurrence = 1                   # 内核第几次返回用户态
```

- 「提前到期」是把虚拟时间拨到本 CPU 定时器的到期时刻，中断照常投递，内核读到的时钟和中断一致。定时器没开时不起作用。周期、固定计数和随机注入也作用于正在停机等中断的 CPU；中断关着时，它们照样把时间拨过去，中断挂起，等开中断后投递，只有处理函数关着中断运行时才作废。副作用：时间走得快，测试自己写死的等待时限可能因此超时。
- 什么时候算「到达」：先要求该 CPU 开着中断。`raise` 时还要求定时器开着；`hold` 时，要求那种中断真的挂起。
- **配置不能凭空产生中断，只能让定时器提前到期。** `source` 写 `"ipi"` 或线号时，必须同时写 `mode = "hold"`，否则启动时报错：没人发过的核间中断、设备没有发过的中断，真机上都不会出现。周期、固定计数和随机注入也都只作用于定时器。
- `[irq]` 里不认识的键报错。

### 快照：启动一次，分出多次运行
r[ifs.config.snapshot]

启动内核占一次运行的大部分时间，很多次运行只有启动之后的部分不同。写上 `[snapshot]`，解释器走到指定位置就复制自己，每个**分支**从那里各跑各的；原来的那次运行叫**母本**。为什么这样做、省多少、位置怎么选，见[快照提案](../proposals/snapshot.md)。

**和「从头单独跑、在同一位置换上同样设定」的运行相比，分支的控制流和时间逐步相同，结束时模拟物理内存相同**（怎么核对、在哪些内核和场景上核对过，见[提案](../proposals/snapshot.md#r-snapshot.design.equivalence)）。

写法一：一个位置，若干分支。母本走到位置、分完就结束。

```toml
[snapshot]
function = "kernel_main"   # 启动做完之后才走到的函数；星绽的测试内核，测试从 kernel_main 开始
block = 0                  # 位置的写法和 [[smp.switch]] 相同，还有 exact、within、statement、occurrence
                           # （第几次到达，默认 1，和中断开没开无关）；
                           # 或者只写 user = true：内核第一次返回用户态
dir = "out"                # 每个分支的输出 out/<分支>.log，汇总 out/results.tsv
jobs = 4                   # 最多同时跑几个分支，默认 1；母本自己不算，名额满了它就停下等
timeout_secs = 1200        # 单个分支的时限，可不写

[[snapshot.branch]]
name = "seed-1"
smp_seed = 1               # 从这里起，换 CPU 的随机选择改用这个种子

[[snapshot.branch]]
name = "timer"
[[snapshot.branch.inject]] # 从这里起多一条 [[irq.inject]]，写法相同，到达次数从分叉处开始数
function = "do_work"
block = 3
```

分支能换四样，都可以不写（什么都不换用作对照）：

| 键 | 换什么 |
|---|---|
| `smp_seed` | 换 CPU 的随机种子；只有一个 CPU 时写了报错 |
| `irq_seed` | 随机中断注入的种子；没有开随机注入时写了报错 |
| `inject` | 多几条定点中断 |
| `program` | 内核最先启动哪段[用户程序](#r-ifs.user.rust)。先把几段都用 `u_addr(…, usize::MAX)` 登记好，这里写名字的一部分，必须恰好对上一段。对不上，或者分支里内核一直没有启动它，都报错 |

写法二：每个注入点一个分支。

```toml
[snapshot]
each_inject = true
dir = "out"

[[irq.inject]]             # 分支 inject-0
function = "f"
block = 0
[[irq.inject]]             # 分支 inject-1
function = "f"
block = 1
```

每条 `[[irq.inject]]` 到点时分出一个分支，分支里只有这一条；母本自己不在这些点注入，接着走，直到所有条目都分完（`hold` 时，它一路扣着那种中断）。没走到的条目，或者中断扣到 `max_hold_steps` 只好放行的条目，没有分支，`results.tsv` 里也没有这一行；母本输出里记 `action=not-reached`，不算失败。所有条目的 `mode` 要一样；`hold` 时 `source` 和 `max_hold_steps` 也要一样。总仓的 [`tool/irq-sweep.py`][irq-sweep] `--fork` 用的就是它：对一个函数里的每个程序点各试一次中断。

- **重现某一个分支**：加一行 `only = "<分支>"`，不分叉，从头单独跑它，输出直接打印，不写 `results.tsv`。
- **结果**：`results.tsv` 第一行是表头，然后每个分支一行，按结束的先后排，依次是名字、退出码（或 `timeout`、`signal-N`）、用时毫秒、分叉时已执行的基本块数；最后一行 `base` 是母本。有分支不是 0，整个运行的退出码就不是 0。写法一里，母本没有走到位置也是错误。不写 `dir` 时，分支的输出在它结束后由母本打印。
- `steps = N`（要同时写 `dir`）：每 N 个基本块把走过的路记成一行哈希，写进 `<dir>/<分支>.steps`，结束时再记一行模拟物理内存的哈希，用来核对两次运行的控制流、时间和最后的内存，平时不用写。哈希是累计的，隔 N 块记一行也不会漏掉中间的块；它不含数据值（[能证明什么](../proposals/snapshot.md#r-snapshot.design.equivalence)）。
- **限制**：只支持 Linux 主机；分支里不再分叉。会让各分支共用宿主机资源、或者让解释器多出线程的选项，同时写了就在启动时报错：`-Zmiri-disable-isolation`、`-Zmiri-native-lib`、`-Zmiri-many-seeds`、`-Zmiri-genmc`、`-Zmiri-measureme`、`-Zthreads` 大于 1、环境变量 `MIRI_TRACING`、调试器、`[[virtio_gpu]]` 的 `screendump`。`-Zself-profile` 也属于这一类，但现在启动时不会拒绝，不要和快照一起用。

### 设备
r[ifs.config.device]

都写成列表，`base_addr` 和 `irq` 必填，窗口 0x200 字节，不能重叠，线号不能重复：

| 段 | 其余字段 |
|---|---|
| `[[virtio_blk]]` | `capacity_sectors`、`file`（磁盘内容）、`delay`（纳秒，0 表示写寄存器那一刻就完成） |
| `[[virtio_console]]` | `[[virtio_console.input]]`：`after`、`delay`、`bytes` |
| `[[virtio_keyboard]]` | `[[virtio_keyboard.input]]`：`after`、`delay`、`key`、`down` |
| `[[virtio_net]]` | `mac`、`peer`（`"loopback"` 发出的都收回来，或 `"none"`） |
| `[[virtio_gpu]]` | `screendump`（把画面存成文件） |
| `[[virtio_rng]]`、`[[virtio_mmio_empty]]` | 无 |

- 输入的 `after`：控制台显示过这段文字之后才到；空表示上一项到达之后。`delay`：再过多少纳秒。控制台输入在驱动还没给缓冲区时留着；键盘输入在驱动没准备好时丢掉（照 QEMU）。
- 顶层 `dma_translation = true`：设备访问内存经过地址转换（见[DMA](#r-ifs.dma)）。
- 旧的平台设备段写了就报错：`lapic`、`ioapic`、`pit`、`hpet`、`acpi`、`rtc`、`clint`、`plic`、`uart16550`、`i8042`、`isa_debug_exit`、`pflash_cfi01`、`pci`、各 `virtio_*_pci`、`cpu_reg`。`[cpuid]` 暂时还认，四个移植层都切完、没人用了再删。

### 用户程序
r[ifs.config.user]

新程序请写成 [Rust 函数](#r-ifs.user.rust)。下面是旧的步骤写法，已有程序转写完后会删除。

`[user] program` 是一个步骤文件，或几个文件的列表；列表里可以写 `{ file = "…", entry = 地址 }`，表示内核从该地址启动的就是这个程序。步骤也可以直接写在 `[[user.step]]`。文件里 `[[step]]` 是程序本身，`[[child]]` 是它 `fork` 出来的进程或线程，`[[handler]]` 是信号处理函数。

一步是下列之一：

| 写法 | 做什么 |
|---|---|
| `nr = N, args = [...]` | 系统调用。参数可以引用前面某步的返回值（`$name`）或处理函数的地址（`@name`） |
| `write = 地址` | 写用户内存，内容用 `data`、`hex` 或 `value` + `size` 给出 |
| `check = 地址` | 读用户内存并比较，可带 `mask` |
| `load = 地址, size, name` | 读一个整数，供后面的步骤引用 |
| `run = 纳秒` | 计算这么久；没有这种步骤，用户程序不花时间，用户态里就不会来时钟中断 |
| `ret = 地址` | 从处理函数返回 |

`expect` 检查返回值；`label`、`else`、`then` 控制下一步去哪；`child` 写在 `fork` 那一步上，指明子进程的步骤。细节见解释器 [`kmiri_user.rs`][user-rs] 开头。

## 局限
r[ifs.limits]

检查不到的，或和真机不同的：

- **原生架构层不执行**。原生的中断控制器、定时器驱动和入口汇编里的 UB 查不到。
- **中断**：核间中断不分类型、不分优先级；设备线没有优先级。设备线固定送 0 号 CPU（见[设备中断线](#r-ifs.irq-line)）。设备状态在投递前被清掉时，KMiri 取消投递，走不到处理函数「空来一次」的情形（见[设备中断线](#r-ifs.irq-line)）。
- **和 QEMU 的 RISC-V 机器不同**：驱动应答了线却不清设备状态时，KMiri 按 PLIC 规范反复进中断，QEMU 不会（见[设备中断线](#r-ifs.irq-line)）。这类内核在 QEMU 上能启动，在 KMiri 下可能卡在启动里；卡住是内核驱动没按规范做，不是 UB。
- **时间**：没有墙上时钟；虚拟时间按基本块走，不反映真实快慢。
- **裸页帧不查竞争和别名**。用户内存落在裸页帧上时，内核普通读写和用户写的真竞争会漏。
- **对象**：按整数地址访问时，从对象起点开始、越过末尾但没出块的，不报；从对象中间开始越过末尾的照报（见[对象](#r-ifs.memory.object)）。对象归还之后，只要所在的块还在，按地址写那里也不报；按地址读，只在那里还没被重新写过时报读未初始化。带来源的旧指针照报释放后使用。
- **设备同步偏多**：任何一次中断投递都算所有设备 → 内核同步。只会漏报，不会误报。内核经另一处映射碰已交出的内存时，认不出它已交出，volatile 的豁免不生效。
- **用户写和内核原子读并发**：真机上可能读到撕裂的值，KMiri 只会读到写之前或之后的完整值。
- **用户程序和快表**：用户程序的访问能不能成功，直接看页表；落到哪个页帧，仍经快表。所以撤掉映射或收回写权限后忘了冲刷，用户程序在真机上可能还能访问，KMiri 里是缺页，不报；改映射到别的页帧后忘了冲刷，仍查得出。
- **没有来源的地址**（整数转成的指针）：别名检查分不清它来自哪个引用。
- **中断处理函数和被打断的代码**算同一条执行流，两者之间不报数据竞争。
- **页表**：内核的普通读写只看「有没有映射、映射到哪」，不看可写位；查可写位的是「[整块拷贝](#r-ifs.bulk)」一节带 `fault` 的原语和用户程序的访问。
- **有地址转换的机器**：按字节查登记，比真机按页拦要严。「virtio-mmio 加地址转换」是抽象机器上的组合。
- **线程指针**：`tls` 只由内核自己存取，KMiri 不用它。
- **用户程序是改写的**：它按原来的 C 测试写成 Rust，不是原来的机器码；和原程序是否一致，靠在原生内核上比较两者的系统调用来确认。
- **用户程序的停顿次数有上限**（约 1,700 万次系统调用、缺页和中断合计），超过时报 `unsupported operation`。
- **调度是抽样**：多 CPU 的交错、中断到达的时机，一次运行只走一种；没报不等于没有。

用户程序相关的结论依赖三个前提，任一个不成立要重看：`user_step` 不在持锁或关抢占的上下文里被调用；内核没有「靠进出用户态来同步」的合法写法；Rust 没有把「汇编或另一地址空间里的访问」规定成非原子访问。

## 签名
r[ifs.signatures]

可以直接抄进移植层。KMiri 只核对名字、调用约定和参数个数，参数类型写错查不出来。

```rust
unsafe extern "Rust" {
    // 时间与中断
    fn kern_miri_time_now() -> u64;
    fn kern_miri_timer_set(deadline: u64);
    fn kern_miri_ipi_send(cpu: usize);
    fn kern_miri_irq_line_set_masked(line: u32, masked: bool);
    fn kern_miri_irq_line_ack(line: u32);
    fn kern_miri_irq_enable();
    fn kern_miri_irq_disable();
    fn kern_miri_irq_is_enabled() -> bool;
    fn kern_miri_register_irq_entry(entry: fn(kind: u32, line: u32));
    fn kern_miri_wait_for_interrupt(enable_irq: bool);

    // CPU 与上下文
    fn kern_miri_current_cpu() -> usize;
    fn kern_miri_start_cpu(cpu: usize, func: fn(usize), arg: usize, stack_end: usize, stack_size: usize);
    fn kern_miri_cpu_stop() -> !;
    fn kern_miri_context_create(func: fn(usize), arg: usize, stack_end: usize, stack_size: usize) -> usize;
    fn kern_miri_context_switch(id: usize);
    fn kern_miri_jump(pc: usize, regs: *const usize, nregs: usize) -> !;

    // 关机
    fn kern_miri_power_off(code: u32) -> !;

    // DMA
    fn kern_miri_dma_map(daddr: usize, ptr: *mut u8, len: usize, dir: usize);
    fn kern_miri_dma_unmap(daddr: usize, len: usize);

    // 内存记账
    fn kern_miri_alloc_pages(paddr: usize, count: usize);
    fn kern_miri_dealloc_pages(paddr: usize, count: usize);
    fn kern_miri_pool_born(ptr: *mut u8, size: usize, align: usize);
    fn kern_miri_pool_died(ptr: *mut u8, size: usize);
    fn kern_miri_object_born(ptr: *mut u8, size: usize, align: usize) -> *mut u8;
    fn kern_miri_object_died(ptr: *mut u8, size: usize, align: usize) -> *mut u8;
    fn kern_miri_object_realloc_begin(ptr: *mut u8) -> *mut u8;
    fn kern_miri_object_realloc_end(old: *mut u8, new: *mut u8, size: usize, align: usize) -> *mut u8;
    fn kern_miri_link_section_copy(name: *const u8, name_len: usize, dst: *mut u8);

    // 页表与快表
    fn kern_miri_set_root_page_table(paddr: usize);
    fn kern_miri_tlb_flush_addr(vaddr: usize);
    fn kern_miri_tlb_flush_all(global: bool);

    // 整块拷贝与可缺页访问；fault 为空，或指向两个 usize
    fn kern_miri_copy(dst: *mut u8, src: *const u8, len: usize, fault: *mut usize) -> usize;
    fn kern_miri_atomic_load_u32(ptr: *const u32, fault: *mut usize) -> u32;
    fn kern_miri_atomic_cmpxchg_u32(ptr: *mut u32, expected: u32, new: u32, fault: *mut usize) -> u32;

    // 用户程序
    fn kern_miri_user_step(ctx: usize, pos: *mut UserPosition, why: *mut UserEntry);
}
```

只给用户程序用的：

```rust
unsafe extern "Rust" {
    fn kern_miri_u_active() -> bool;
    fn kern_miri_u_alloc(size: usize, align: usize) -> *mut u8;
    fn kern_miri_u_dealloc(ptr: *mut u8, size: usize, align: usize);
    fn kern_miri_u_call(nr: usize, args: *const usize, ret: *mut usize);
    fn kern_miri_u_child(func: fn(*const u8), data: *const u8, size: usize);
    fn kern_miri_u_addr(func: fn(*const u8), at: usize) -> usize;
    fn kern_miri_u_load(addr: usize, dst: *mut u8, len: usize, atomic: bool);
    fn kern_miri_u_store(addr: usize, src: *const u8, len: usize, atomic: bool);
    fn kern_miri_u_cas(addr: usize, old: *mut u8, new: *const u8, len: usize);
}
```

[irq-sweep]: https://github.com/TongmingLAIC/KMiri-rs/blob/ddc9aee94d5b20463d4bc2d22922a7ef75d5ba82/tool/irq-sweep.py
[kmiri-16ab]: https://github.com/KMiri-rs/KMiri/tree/16ab81b53daf82e357d0c6cb0c60ae1f309f1e60
[kmiri]: https://github.com/KMiri-rs/KMiri/tree/313f646461c6d992e05143a452096a3745f275af
[user-rs]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/kmiri_user.rs
[user-flow-rs]: https://github.com/KMiri-rs/KMiri/blob/ab743c1f503394bb6fb6aa5d420d9965078e918f/src/shims/kmiri_user_flow.rs
[user-programs]: https://github.com/TongmingLAIC/KMiri-rs/tree/06b8b2f0647f635fa5105b1406594a05e06dfb01/user-programs
[qemu-ref]: https://github.com/KMiri-rs/KMiri/tree/313f646461c6d992e05143a452096a3745f275af/dev/qemu-reference
