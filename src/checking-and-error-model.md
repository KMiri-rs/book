# 检查能力与错误模型

本章回答一个问题：KMiri 能查出哪些未定义行为（UB）。答案不是罗列已经找到的 bug，而是从接口推出来：判定一条规则需要知道什么，这些信息 KMiri 从哪里得到，得不到的就查不了。

支持哪些内核功能、不支持哪些，见[支持范围](support-scope.md)。报告里各种标题的含义见[报错](core-design/kernel-interface-semantics.md#r-ifs.errors)。代码事实按解释器 [16ab81b][kmiri] 核对。

## 推导的办法
r[checks.method]

UB 按[引言](intro.md#r-intro.background)分三层：语言级、环境级、架构级。三层的判定都靠同一件事：在出错的那一步，KMiri 手里的状态足够说明它违反了规则。状态有四个来源：

| 来源 | 给出什么 | 要不要改内核 |
|---|---|---|
| MIR 本身 | 每次访问的地址、大小、类型、是不是原子，引用怎么产生 | 不改 |
| 访问拦截 | 哪些 volatile 读写是在操作设备、哪些落在裸页帧上；内核的 `memcpy` | 不改 |
| 机器描述 | 有多少内存、几个 CPU、哪些设备 | 不改 |
| 原语（`kern_miri_*`） | MIR 里看不出来的事：内存什么时候归谁、现在跑哪条执行流、用哪张页表、有没有关中断 | 移植层调用，另在分配器和 DMA 边界有钩子 |

原版 Miri 只有第一种来源，加上它自己扮演操作系统时知道的内存分配和线程。内核自己做这两件事，所以缺的正是后三种。

## 语言级
r[checks.language]

左列是 Rust 参考手册[列出的 UB][reference-ub]。除了注明「KMiri 查」的，规则和检查代码都是 Miri 的；KMiri 补的是「内核里要知道什么」。

| 规则 | 判定需要知道什么 | 内核里从哪来 |
|---|---|---|
| 数据竞争 | 两次访问是谁做的，有没有先后关系 | 执行流：`context_create`、`context_switch`、`start_cpu`。跨 CPU 的先后：`ipi_send`。和设备的先后：`dma_map`、`dma_unmap`、会做 DMA 的设备的寄存器读写、对已交给设备的内存做 volatile 或原子访问、中断。其余来自 MIR 里的原子操作，以及 `atomic_load_u32`、`atomic_cmpxchg_u32` 两个原语 |
| 访问悬垂的地址（释放后使用、越界） | 每个对象的起止地址，什么时候开始和结束 | `object_born`、`object_died` 等对象原语；下层是 `pool_born`、`pool_died`、`alloc_pages`、`dealloc_pages`；没有页帧层的内核（Tock、BlueOS），下层是机器描述里的 `[[pool]]`。栈上的变量由 Miri 记录，栈的内存归还时一起结束 |
| 未对齐的访问 | 地址和类型 | MIR。对象交出时，分配器给的地址是否满足要求的对齐，由 KMiri 查 |
| 越界的字段或下标计算 | 对象的边界 | 同「悬垂」一行 |
| 别名规则 | 引用从哪个指针来，中间有没有别的访问 | MIR，加上对象的边界和中断的插入点（`irq_enable`、`irq_disable`、`register_irq_entry`）。默认是否打开[因内核而异](support-scope.md#r-scope.kernels) |
| 改写不可变的字节 | 这段内存可不可写 | MIR。设备写入也按这条查 |
| 无效的值（包括读未初始化） | 每个字节有没有写过，指针来自哪个对象 | MIR。内核用 `copy` 搬内存时，每个字节「有没有写过」的状态跟着搬；指针来源只在两边都是 Rust 分配时才跟着搬 |
| 编译器内建函数的前提、调用约定、不该展开的地方展开 | 调用双方的签名 | MIR |
| 用了 CPU 没有的特性 | 机器有哪些特性 | 编译选项；x86-64 上 KMiri 另外固定提供 `rdrand` |
| 内联汇编写错 | 汇编的效果 | **查不了**：汇编不解释 |
| 违反 Rust 运行时的假设 | 栈帧是不是正常结束 | 部分能查，由 KMiri 查：切回一条栈已经归还的执行流、归还正在运行的栈，都报 UB |

有几处判定比用户态弱，会漏报：

- **用整数算出来的地址**没有指针来源。别名检查分不清它是从哪个引用来的。它碰到一个已经归还的对象时，如果那里已经交给新的对象，就算碰新对象；否则只要对象所在的块还在，就算碰这个块。两种情形下写都不报释放后使用；读只在那里还没被重新写过时，报读未初始化。从一个活着的对象的起点开始、越过末尾但没出块的，也不报。起点已经在对象之外的，KMiri 不知道它本来想访问哪个对象：落在块里的空闲处就算碰这个块，落在另一个活着的对象里就算碰那个对象，只要没有越出它们，就不报越界（读到没写过的字节，仍报读未初始化）。起点在对象中间、越过末尾的照报。带来源的指针没有这个问题。
- **中断处理函数和被打断的代码**算同一条执行流，两者之间不报数据竞争。
- **裸页帧**上的访问不查数据竞争和别名。
- **任何一次中断投递**都算设备和内核同步过。

其他局限见[接口的局限](core-design/kernel-interface-semantics.md#r-ifs.limits)。

## 环境级
r[checks.environment]

语言规则成立的前提，是内核把内存、映射和栈管对了。这一层查的就是这个前提。

| 规则 | 判定需要知道什么 | 从哪来 | 报告标题 |
|---|---|---|---|
| 一个页帧不能同时交给两处，也不能重复归还 | 每个页帧的状态 | `alloc_pages`、`dealloc_pages` | `machine rule violation (frame)` |
| 块要建在已经交出的页帧上，对象不能伸到块外面（可以跨在首尾相接的两块之间） | 页帧、块的范围 | `pool_born`、`object_born` | 同上。有页表的机器上，对象交在没有交出的页帧上，报 `unsupported operation` |
| 对象之间不能重叠；归还时的布局要和分配时相同 | 对象的范围和布局 | `object_born`、`object_died` | `Undefined Behavior` |
| 页帧里没写过的内容不能用 | 每个字节有没有写过 | 页帧交出时算未初始化 | 直接从裸页帧做 volatile 读或 `atomic_load_u32`：`machine rule violation (frame)`；成为块、对象或拷进 Rust 内存之后再用：`Undefined Behavior` |
| 归还页帧之前，要让用过旧映射的 CPU 都冲刷 | 每个 CPU 记着哪些翻译，页帧什么时候归还 | `tlb_flush_addr`、`tlb_flush_all`、`dealloc_pages`，配置里打开 `[tlb]` | `machine rule violation (translation)`。真的经旧翻译去访问时才报；页帧还没归还的，只打印一次警告 |
| 不能切到栈已经归还的执行流 | 每条执行流的栈在哪，还在不在 | `context_create`、`context_switch` 和归还内存的原语 | `Undefined Behavior` |

用户程序的访问能不能成功，直接看页表；落到哪个页帧，仍经快表。所以撤掉映射或收回写权限后忘了冲刷，会漏报：真机上用户程序可能还能接着访问，KMiri 里是缺页。改映射到别的页帧后忘了冲刷，仍查得出。

用户程序读裸页帧时，直接取页帧里现有的字节，不看有没有写过。所以内核把没清零的裸页帧映射给用户程序，这里查不出来。用户页属于块或对象时不受影响，读没写过的字节照样报。

KMiri 不会在写页表的时候检查映射，也不证明「没有重复映射」这类全局性质。写错的映射多数要等有访问经过它才看得出来。例外是少数原语会顺带核对自己用到的那一段（有页表的机器上）：`pool_born` 要求整块的每一页都有映射；页帧不连续的块归还时，要求映射的还是原来的页帧；`dma_map` 要求交出的内存都有映射。查有没有映射时，内核代码映射和启动时的线性映射也算。

## 架构级
r[checks.architecture]

这一层只查会影响 MIR 执行或判定的约定，所以范围最窄。

| 规则 | 从哪来 | 报告标题 |
|---|---|---|
| 设备只能碰内核交出、方向相符、还没收回的内存 | `dma_map`、`dma_unmap` 和设备每次读写的地址 | `machine rule violation (dma)` |
| 设备读写内核内存时，同样要遵守那段内存的 Rust 规则 | 同上 | `Undefined Behavior`。例外：设备读到没写过的字节，或地址不在内存里，报 `unsupported operation` |
| 设备寄存器要用 volatile、按规定的宽度访问 | 访问拦截 | `unsupported operation`：会停下，但不判定内核有错（[设备寄存器](core-design/kernel-interface-semantics.md#r-ifs.mmio)） |

查不了的：控制寄存器配置错误、中断控制器和 IOMMU 的编程错误、忘了给设备写内存屏障。机器里没有这些部件，或者没有模拟这种效果，见[不支持什么](support-scope.md#r-scope.unsupported)。

## 边界
r[checks.limits]

- 只对实际执行到的路径和打开的检查下结论。没报不等于没有，理由见[报了和没报](support-scope.md#r-scope.reading)。
- 用户程序和内核共用一次执行，但错误分开报：程序自己的错误标题是 `user program error`。
- 「一次访问是不是 UB」基本沿用 Miri 的规则。主要的不同有：
  - 查数据竞争时，用户程序访问用户内存、内核做可缺页的拷贝，都不算内核的 Rust 代码：按逐字节的宽松原子访问对待，和原子访问、和彼此都不算竞争。内核没有同步就用普通读写碰同一处，仍报内核的数据竞争（[谁和谁会算竞争](core-design/kernel-interface-semantics.md#r-ifs.race)）。放宽的只有数据竞争：这些访问碰到块或对象时，越界、释放后使用等照样查；用 Rust 写的用户程序，自己的 UB 也照查，标题是 `user program error`。
  - 裸页帧不是 Rust 的分配。内核只能用 volatile 读写、整块拷贝的原语和 `atomic_load_u32`、`atomic_cmpxchg_u32` 两个原子原语碰它，这些访问只查对齐、是否初始化、是否归还，不查数据竞争和别名；用普通读写去碰，报 `Undefined Behavior`（悬垂指针）；例外是经用户地址、跨页访问[映射给用户态的页](core-design/kernel-interface-semantics.md#r-ifs.user.view)。
  - 内核对已经交给设备的内存做 volatile 或原子访问，算和设备同步过，不报竞争。
  - 上文列出的整数地址和中断处理函数。

## 拿到报告以后
r[checks.triage]

先看标题，区分 UB、违反机器规则、不支持、原语用法错和内核自己的 panic。保留第一条诊断、调用栈、涉及的地址和分配、执行的 CPU。然后沿调用栈往回查：是内核的代码、移植层的参数，还是机器描述写错了。复现需要的参数和日志见[运行与调试](running-and-debugging.md)。

### 不要只为了让报告消失而改代码
r[checks.triage.patch]

判定是误报，也要写清为什么；判定是真的，也要确认补丁改对了地方。下面三次都是照着检查工具的报告改代码，改完反而坏了：

| 时间 | 工具报了什么 | 怎么改的 | 结果 |
|---|---|---|---|
| 2006–2008，Debian 的 OpenSSL | Valgrind、Purify 报随机数代码用了未初始化的数据。读取确实发生了，不算误报，但其中一处本来无害 | 把两处一模一样的语句都注释掉。[一处可以删，另一处是在加入真正的随机来源][debian-363516] | 生成的密钥可以被猜出来（CVE-2008-0166，[DSA-1571][dsa-1571]） |
| 2021–2022，Linux 的 QAT 加密驱动 | smatch 报 DMA 映射的对象太小，8 字节对 64 字节 | [把映射长度改成 8 字节][qat-patch] | 映射 8 字节、解除 64 字节，打开内核的 DMA 调试选项后，自检时告警。[撤销时写明][qat-revert]原来的代码是对的 |
| 2018，Linux 的 macsec 驱动 | 静态检查器的一条警告；补丁作者据此认为出错路径少放了一次引用 | [加了一次释放][macsec-patch] | 引用其实在别处已经释放，变成多放一次。[作者自己撤销][macsec-revert]，说明是看错了代码 |

三次的共同点是：补丁让报告消失了，但没有弄清那行代码原来在做什么。对 KMiri 的报告，至少做两件事：说出它违反了哪条规则、是哪两处代码造成的；改完之后，用同一个触发程序和内核自己的测试各跑一遍。

[debian-363516]: https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=363516
[dsa-1571]: https://lists.debian.org/debian-security-announce/2008/msg00152.html
[qat-patch]: https://github.com/torvalds/linux/commit/e48767c17718067ba21fb2ef461779ec2506f845
[qat-revert]: https://github.com/torvalds/linux/commit/9c5f21b198d259bfe1191b1fedf08e2eab15b33b
[macsec-patch]: https://github.com/torvalds/linux/commit/5dcd8400884cc4a043a6d4617e042489e5d566a9
[macsec-revert]: https://github.com/torvalds/linux/commit/bd28899dd34f9283c567f7eeb31bb546f10820b5
[kmiri]: https://github.com/KMiri-rs/KMiri/tree/16ab81b53daf82e357d0c6cb0c60ae1f309f1e60
[reference-ub]: https://doc.rust-lang.org/reference/behavior-considered-undefined.html
