# 多核与 SMP 模拟

本文描述 KMiri 的多核执行模型及其并发检查边界。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 的目标。

## 功能清单

r[kernel-smp.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 启动多个 CPU | √ | 内核用 `start_cpu` 逐个启动，从核开始时中断关着，继承启动者的页表根。每个 CPU 有自己的执行上下文和停机状态。 |
| 保留内核自己的任务调度器 | √ | KMiri 只决定哪个 CPU 走下一步，CPU 上运行哪个任务由内核决定。 |
| 多 CPU 交错执行 | √ | 在 MIR 基本块末尾按 `[smp]` 的 `switch_rate` 和 `seed` 抽样切换，也可用 `[[smp.switch]]` 在指定程序点切换。 |
| 核间中断与唤醒 | √ | `ipi_send` 之前做的事先于接收方的处理函数。 |
| 跨 CPU 数据竞争与内存安全检查 | √ | 检查实际执行到的访问，覆盖取决于交错。 |
| 每 CPU 页表根与可选的快表 | √ | 见[页表模型](kernel-page-tables.md)。 |
| 每 CPU 定时器 | √ | 见[定时器与设备事件](kernel-timers-events.md)。 |
| CPU 永久停下 | √ | `cpu_stop`，之后任何中断都不再唤醒它。 |
| 用宿主线程真正并行 | - | 一个解释器轮流推进各 CPU。 |
| 穷举所有交错 | - | 按种子抽样，不是完备的模型检查。 |
| 缓存一致性协议、真实核及总线时序 | × | 不属于抽象执行的模拟目标。 |

星绽、DragonOS 和 BlueOS 在 KMiri 下能跑多核，Tock 是单核内核。

## 如何解释并发结果

r[kernel-smp.interpreting-results]

切换到另一个 CPU 本身不产生先后关系。分析竞争时，除了锁、原子与屏障，还要核对启动从核、核间中断和 [DMA 交接](kernel-mmio-dma.md)等路径上的同步。一次运行只覆盖实际抽到的交错，没报错不能证明没有数据竞争。

报告多核测试结果时，应注明 CPU 数、种子和切换概率、从核是否启动、核间中断是否发生、目标处理函数是否执行，以及错误属于 UB、测试断言失败、不支持还是解释器内部错误。星绽的测试内核与完整内核要分开统计，不能由前者推断后者覆盖完整。

## 源代码

r[kernel-smp.sources]

[程序点切换][points]、[CPU 调度][scheduler]、[CPU 的状态与上下文][thread]、[核间中断][irq]、[多核设计说明](../smp/design.md)

[points]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/mirch/irq_points.rs
[scheduler]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/concurrency/scheduler.rs
[thread]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/concurrency/thread.rs
[irq]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/mirch/irq.rs
