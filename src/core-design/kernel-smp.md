# 多核与 SMP 模拟

本文描述 KMiri 当前 SMP 执行模型及其并发检查边界。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 目标。

## 功能清单

r[kernel-smp.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 启动多个模拟 CPU | √ | 每个 CPU 有独立解释执行上下文、CPU-local 状态和 halted 状态。 |
| 保留内核自己的线程/任务调度器 | √ | KMiri 调度模拟 CPU；内核仍决定任务调度。 |
| 多 CPU 在 MIR 基本块边界交错执行 | √ | 按 seed/rate 做可重放的交错采样。 |
| IPI 目标队列和 CPU 唤醒 | √ | 支持基础跨 CPU 通知路径。 |
| 跨 CPU 数据竞争与内存安全检查 | √ | Miri 抽象机检查实际执行到的访问；覆盖取决于交错。 |
| 宿主线程真实并行运行 guest CPU | - | 单个 Miri 执行器串行推进 CPU。 |
| 穷举所有 CPU 调度与事件顺序 | - | seed/rate 采样不是完备模型检查。 |
| 每 CPU LAPIC timer 与各架构完整 timer 模型 | - | RISC-V CLINT 有 per-hart compare；x86 并无完整 per-CPU LAPIC timer。 |
| 物理缓存一致性协议、真实核及总线时序 | × | 不属于 Miri 抽象执行器的模拟目标。 |

## 如何解释并发结果

r[kernel-smp.interpreting-results]

交错切换本身不建立 happens-before。只有内核代码中的同步操作能建立程序同步关系；因此锁、原子和屏障的错误使用仍可由 Miri 检查。另一方面，一次运行只覆盖实际选出的调度交错；未报错不能证明无 data race。

报告 SMP 测试结果时，应注明 CPU 数、seed/rate、是否启动 AP、IPI 是否发生、目标 handler 是否执行，以及错误属于 UB、测试断言失败、unsupported 还是执行器内部错误。Asterinas 的 SMP 测试内核与完整内核覆盖需分别统计，不能由前者推断后者覆盖完整。

## 源代码

r[kernel-smp.sources]

[KMiri CPU 调度器][smp-scheduler]、[KMiri CPU/IRQ 状态与 IPI 队列][machine-code]、[SMP 设计说明][smp-design]

[smp-scheduler]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/concurrency/scheduler.rs
[machine-code]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/machine.rs
[smp-design]: https://github.com/KMiri-rs/book/blob/ce33297a96a1c232e5b227b340d17de50310dccc/src/smp/design.md
