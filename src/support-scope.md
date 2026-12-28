# 支持范围

本章说明 KMiri 支持什么、不支持什么，以及每一条的理由。能查出哪些未定义行为（UB），见[检查能力与错误模型](checking-and-error-model.md)。

行为按解释器 [16ab81b][kmiri] 的代码核对。四个内核的版本是星绽 [9b048c7][ast]、DragonOS [a114daf][dos]、Tock [0b8e25c][tock]、BlueOS [4fd6074][bos]。

## 按什么定的
r[scope.rule]

KMiri 解释执行内核的 MIR（Rust 编译器的中间代码），并在每一步检查有没有违反规则。所以一样东西要不要放进这台机器，只看两个问题：

1. 它会不会改变**接下来执行哪条 MIR**？
2. 它会不会改变**这条 MIR 是不是 UB**？

两个都不会的，不做。例如通用寄存器和段表：内核的 MIR 看不到它们，它们怎么变都不影响执行和判定。反过来，「这 64 字节现在是不是一个对象」在硬件上不存在，却决定一次访问是不是释放后使用，所以必须有。

会改变、但目前没有做的，就是缺口。[不支持什么](#r-scope.unsupported)一节把它们和前一种分开标。

## 支持什么
r[scope.supported]

| 内容 | 支持到哪 | 为什么需要 |
|---|---|---|
| 架构层以外的 Rust 代码 | 原样解释执行，Miri 的检查全部适用 | 这是要查的对象 |
| 内核自己管的内存 | 页帧、块、对象三层，各有开始和结束（[内存三层](core-design/kernel-interface-semantics.md#r-ifs.memory.layers)） | 决定访问是不是越界、释放后使用、读未初始化 |
| 页表 | 一种四级格式，内核自己建表、改表（[格式](core-design/kernel-interface-semantics.md#r-ifs.page-table.format)） | 决定一个地址落在哪块内存 |
| 快表（TLB） | 每个 CPU 一份，机器描述里写 `[tlb]` 才有。用户程序的访问能不能成功直接看页表，落到哪个页帧仍经快表 | 忘了冲刷时，访问会落到旧的页帧 |
| 任务切换 | 内核的调度器照常运行，只把切换栈的汇编换掉 | 决定接下来跑谁，以及谁先谁后 |
| 多个 CPU | 随机交错，由种子决定，可以重放。随机切换只在基本块末尾；也可以指定切换点，精确到语句 | 数据竞争要在交错中才出现 |
| 中断 | 定时器、核间中断、设备中断线。按机器的规则，中断开着时任何两条语句之间都可能来中断；默认只在基本块开头投递，是为了省时间，写 `unit = "statement"` 可以改成每条语句（[投递时机](core-design/kernel-interface-semantics.md#r-ifs.irq-entry)） | 处理函数会插进被打断的代码中间 |
| 设备 | virtio-mmio 的块设备、控制台、网卡、随机数、显卡、键盘 | 驱动要有设备应答才跑得下去；设备会读写内核的内存 |
| DMA | 设备只能碰内核交出、方向相符、还没收回的内存；可以选择带不带地址转换（[DMA](core-design/kernel-interface-semantics.md#r-ifs.dma)） | 设备不受 Rust 约束，却能改 Rust 的对象 |
| 用户程序 | 写成 Rust 函数，或者用旧写法在机器描述的 `[user]` 里列出步骤；真的走内核的系统调用、缺页、信号和调度（[用户程序怎么写](core-design/kernel-interface-semantics.md#r-ifs.user.rust)） | 很多内核路径只有用户程序能触发 |
| 弱内存 | 沿用 Miri 的模拟，默认打开：原子读可能读到旧值。Miri 自己说明它[不完整][miri-readme] | 决定原子读读到什么 |

## 不支持什么
r[scope.unsupported]

「原因」一列分四种：

- **不影响判定**：按[上面的两个问题](#r-scope.rule)，不需要。
- **不算 UB**：Rust 的规则里它不是未定义行为。
- **做不到**：它不是 MIR，解释器执行不了；或者 MIR 没有办法表达那种结果。
- **没做**：按同一条标准应该有，现在没有。会造成漏报或跑不下去。

| 内容 | 遇到时会怎样 | 原因 |
|---|---|---|
| 汇编、C 函数、用户程序的机器码 | 都不执行。汇编和 C 函数遇到就报「不支持」并停下；用户程序的机器码由事先写好的用户程序代替，没有可跑的才报错停下。例外是 KMiri 按名字代办的函数：`memcpy`、`memset`、`strlen` 等少数 C 函数，以及三个靠汇编实现的 Rust 函数（`__cpuid_count`，`unwinding` crate 的 `_Unwind_RaiseException` 和 `_Unwind_Backtrace`） | 做不到：不是 MIR。原生架构层整个换成移植层，它里面的 UB 查不到 |
| 运行时改代码、换成另一个内核（kexec）、沿栈帧往回找调用者 | 前两样移植时要绕开。找调用者时，`unwinding` crate 的 `_Unwind_Backtrace` 由 KMiri 代答：调用栈打到标准错误，内核自己一帧也拿不到，然后照常往下跑。别的走栈办法要绕开 | 做不到：MIR 不是可写的字节，栈帧也没有机器布局 |
| 通用寄存器、段表、特权级 | 移植层里没有它们 | 不影响判定 |
| 真实平台的中断控制器、定时器芯片、串口、PCI、ACPI | 机器里没有。驱动按固定地址去读写，会报错停下，所以移植时要让内核不启用它们 | 不影响判定：内核要的是「什么时候来中断」「现在几点」，由原语直接给出。这些驱动自身的 UB 因此查不到 |
| 死锁 | 只在所有 CPU 都停机、又没有事件能唤醒时停下并说明。自旋等锁不会报，表现为一直跑 | 不算 UB：Rust 明确[把死锁排除在外][not-ub] |
| 内存泄漏 | 内核主动关机时不查 | 不算 UB，同上。关机时内核本来就留着大量活对象 |
| 除缺页以外的用户态异常（除零、断点、非法指令） | 用户程序产生不了 | 没做 |
| 内核代码访问没有映射的地址 | 普通访问报错停下，不会变成缺页交给内核。例外有两种，都不会因为没有映射而报：内核代码映射和启动时线性映射范围内的地址，页表里没有也按固定偏移访问；页帧不连续的块还没归还、映射已经撤掉时，访问块里的地址（归还时才核对映射）。访问用户内存要用[可缺页的原语](core-design/kernel-interface-semantics.md#r-ifs.bulk) | 做不到：MIR 的一次普通访问只有「成功」和「UB」两种结果，没有「失败了再接着」 |
| 不可屏蔽中断、中断优先级 | 走不到 | 没做 |
| 给设备看的内存屏障、缓存回写 | 设备总是看到最新内容，忘了写屏障或回写的错误会漏报 | 没做 |
| 撤掉映射后，用户程序仍经过期的快表访问 | 用户程序的访问能不能成功，直接看页表。撤掉映射或收回写权限后忘了冲刷，会漏报 | 没做 |
| IOMMU 自己的缓存 | 收回映射立即生效，忘了冲刷会漏报 | 没做 |
| 禁止内核直接碰用户内存的开关（如 x86 的 SMAP） | 不拦 | 没做 |
| 内核普通写入只读映射 | 不报。只有可缺页的原语和用户程序的访问才查可写位 | 没做 |
| 虚拟化 | 没有 | 没做：客户机是另一个能碰内存、又不守 Rust 规则的参与者 |
| 别的页表格式 | 内核的页表代码要能用 KMiri 的四级格式 | 没做 |
| 含 C 代码的内核（如 Rust for Linux） | C 函数不能解释 | 做不到，见第一行。[附录](appendix/rust-for-linux.md)里的单元测试不代表整个内核 |

## 四个内核各用到哪些
r[scope.kernels]

| | 星绽 | DragonOS | Tock | BlueOS |
|---|---|---|---|---|
| 编译目标 | x86-64 | x86-64 | RV64 | RV64 |
| 页表、快表 | 有 | 有 | 没有页表 | 没有页表 |
| 多个 CPU | 可以 | 可以 | 单核 | 可以 |
| 用户程序 | 有 | 有 | 有 | 这块板子没有用户态 |
| 设备与 DMA | 有 | 有 | 有 | 这块板子没有设备 |
| 默认查别名 | [查（Tree Borrows）][ast-run] | [不查][dos-run] | [CI 脚本里查（Tree Borrows）][tock-ci] | [不查][bos-run] |

没有用到的，都是因为内核或板子自己没有这项功能。逐条原语的对照见[原语总表](core-design/kernel-interface.md#r-iface.primitives)。

DragonOS 和 BlueOS 的运行脚本默认关掉别名检查，都可以手动打开。DragonOS 打开后，启动途中就报别名错误并停下，后面的测试跑不到。所以这两个内核上的结果，默认不包含别名类的 UB。

## 报了和没报，各说明什么
r[scope.reading]

[Miri 的文档][miri-says]写明：它报了 UB，代码就一定有问题；它没报，只说明这一次执行里没有查到，不等于代码没有问题。KMiri 继承了后一半；前一半多了几个前提，因为它还依赖移植层告诉它的事。

**报了，还要看这几件事：**

- 看标题。`Undefined Behavior` 是违反 Rust 的规则；`machine rule violation` 是违反机器的规则；其余几种不说明内核有错（[报错怎么读](core-design/kernel-interface-semantics.md#r-ifs.errors)）。
- 移植层写错会造成误报。最常见的是漏了一处分配或释放的钩子，KMiri 记的状态和内核实际的对不上。刚接入一个内核时要先排除这种情况。
- 别名规则在 Rust 里还没有定稿，报告里会注明「仍是实验性的」。
- 已知有一种写法会误报：内核按地址整块搬走一段里面还有活对象的内存，之后读搬过去的内容（[细节](core-design/kernel-interface-semantics.md#r-ifs.memory.object)）。四个内核都没有这样用。

**没报，可能是因为：**

- 出错的路径没有执行到，或者没有碰上那种交错、那个中断时机。一次运行只走一种，要换种子或指定位置再跑。
- 出错的地方在移植层代替掉的汇编和驱动里，或者在[少数换了实现的地方](core-design/kernel-interface.md#r-iface.porting.other)，例如 DragonOS 按原生大小才会发生的内核栈溢出。
- 落在上一节标「没做」的几项里。
- 记录得比真机宽松。见[语言级](checking-and-error-model.md#r-checks.language)一节末尾列的几条。

完整的清单见[接口的局限](core-design/kernel-interface-semantics.md#r-ifs.limits)。

[kmiri]: https://github.com/KMiri-rs/KMiri/tree/16ab81b53daf82e357d0c6cb0c60ae1f309f1e60
[ast]: https://github.com/KMiri-rs/asterinas/tree/9b048c7aae5b2ebf70d1951f9a23945eb2beae07
[dos]: https://github.com/KMiri-rs/DragonOS/tree/a114dafd8ca2e0523d9cd966d8e97c3244c92e2f
[tock]: https://github.com/KMiri-rs/tock/tree/0b8e25cb7e339c1603ef49d1a7488dbe0a0ab986
[bos]: https://github.com/KMiri-rs/vivoblueos-kernel/tree/4fd60743fbd14f79e841c52117c9b0b4b6ee9def
[miri-readme]: https://github.com/KMiri-rs/KMiri/blob/16ab81b53daf82e357d0c6cb0c60ae1f309f1e60/README.md?plain=1#L76-L79
[miri-says]: https://github.com/KMiri-rs/KMiri/blob/16ab81b53daf82e357d0c6cb0c60ae1f309f1e60/README.md?plain=1#L83-L87
[not-ub]: https://doc.rust-lang.org/reference/behavior-not-considered-unsafe.html
[ast-run]: https://github.com/TongmingLAIC/KMiri-rs/blob/d727762b0025a138a8149afe0b42e33f309ab299/tool/full-test.sh#L276
[dos-run]: https://github.com/KMiri-rs/DragonOS/blob/a114dafd8ca2e0523d9cd966d8e97c3244c92e2f/tools/kmiri/run.sh#L47
[tock-ci]: https://github.com/KMiri-rs/tock/blob/0b8e25cb7e339c1603ef49d1a7488dbe0a0ab986/boards/configurations/kmiri/kmiri-test-ci/ci/ci.sh#L28
[bos-run]: https://github.com/TongmingLAIC/KMiri-rs/blob/d727762b0025a138a8149afe0b42e33f309ab299/blueos/run.sh#L36
