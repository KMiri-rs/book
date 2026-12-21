# 多核与 SMP 模拟

本文描述 KMiri 当前 SMP 执行模型及其并发检查边界。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 目标。

## 功能清单

r[kernel-smp.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 启动多个模拟 CPU | √ | 每个 CPU 有独立解释执行上下文、CPU-local 状态和 halted 状态。 |
| 保留内核自己的线程/任务调度器 | √ | KMiri 调度模拟 CPU；内核仍决定任务调度。 |
| 多 CPU 在 MIR 基本块边界交错执行 | √ | 用 `[smp]` 的 seed 和 switch_rate 采样，也可用 `[[smp.switch]]` 在指定程序点请求切换。 |
| IPI 目标队列和 CPU 唤醒 | √ | 支持基础跨 CPU 通知路径。 |
| 跨 CPU 数据竞争与内存安全检查 | √ | Miri 抽象机检查实际执行到的访问；覆盖取决于交错。 |
| 宿主线程真实并行运行 guest CPU | - | 单个 Miri 执行器串行推进 CPU。 |
| 穷举所有 CPU 调度与事件顺序 | - | seed/rate 采样不是完备模型检查。 |
| 每 CPU 页表根与可选 TLB | √ | 从核启动继承当前根，之后每个 CPU 独立切换与失效。见[页表模型](kernel-page-tables.md)。 |
| 每 CPU 本地定时器 | √ | [x86 LAPIC 倒计时与 RISC-V CLINT](kernel-timers-events.md)均按核维护，支持的模式不同。 |
| 物理缓存一致性协议、真实核及总线时序 | × | 不属于 Miri 抽象执行器的模拟目标。 |

## 如何解释并发结果

r[kernel-smp.interpreting-results]

交错切换本身不建立 happens-before。分析竞争时，除了锁、原子与屏障，还要核对启动从核、IPI 和 [DMA 交接](kernel-mmio-dma.md)等路径上的同步。另一方面，一次运行只覆盖实际选出的调度交错；未报错不能证明无 data race。

报告 SMP 测试结果时，应注明 CPU 数、seed/rate、是否启动 AP、IPI 是否发生、目标 handler 是否执行，以及错误属于 UB、测试断言失败、unsupported 还是执行器内部错误。Asterinas 的 SMP 测试内核与完整内核覆盖需分别统计，不能由前者推断后者覆盖完整。

## 源代码

r[kernel-smp.sources]

[程序点切换][points]、[KMiri CPU 调度器][smp-scheduler]、[KMiri CPU/IRQ 状态与 IPI 队列][machine-code]、[SMP 设计说明][smp-design]

[smp-scheduler]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/concurrency/scheduler.rs
[machine-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/machine.rs
[smp-design]: https://github.com/KMiri-rs/book/blob/ce33297a96a1c232e5b227b340d17de50310dccc/src/smp/design.md

[points]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/irq_points.rs
