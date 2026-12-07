# 定时器与设备事件

KMiri 以虚拟时间推进定时器和设备事件，使驱动/中断处理路径可重放。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 目标。

## 功能清单

r[kernel-timers-events.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 虚拟时钟按执行的 MIR 基本块推进 | √ | 无 CLINT 的机器按基本块推进时间；不是墙钟时间。 |
| CPU 全部等待时跳至最近可唤醒事件 | √ | 包括 CLINT 定时器或设备下一事件。 |
| RISC-V CLINT `mtime`、每 hart `mtimecmp` 和 `msip` | √ | 支持定时器与软件中断的基本寄存器语义。 |
| x86 TSC 读取及 CPUID 报告频率 | √ | TSC 与 KMiri 虚拟时钟对应，不是宿主真实 TSC。 |
| 按配置延迟完成设备请求/输入 | √ | 事件在虚拟时间到达时处理，可固定重放。 |
| 所有架构统一、完整的每 CPU 定时器模型 | - | x86 没有完整 per-CPU LAPIC timer；各架构能力不对称。 |
| 真实墙钟、硬件周期精确计时和物理设备时序 | × | 目标是可复现的解释执行语义，不是 cycle-accurate 仿真。 |

## 事件执行语义

r[kernel-timers-events.event-semantics]

设备通过 `next_event` 告知下一次自主变化的虚拟时间，通过 `advance` 在当前时钟到达该时刻时完成动作。事件驱动的 DMA 在当前活跃 CPU 的解释器上下文中执行；它表示“设备在虚拟时间上稍后完成”，并不表示设备有独立的并行代理线程。

时间模型适合驱动按时钟中断、超时或输入到达推进的内核路径，不适合验证真实频率、精确延迟分布或硬件总线时序。

## 源代码

r[kernel-timers-events.sources]

[KMiri 虚拟时钟][clock-code]、[CLINT][clint-code]、[设备事件调度][bus-code]、[CPU 等待与事件跳进][scheduler-code]

[clock-code]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/clock.rs
[clint-code]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/clint.rs
[bus-code]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/bus.rs
[scheduler-code]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/concurrency/scheduler.rs
