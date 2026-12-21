# 定时器与设备事件

KMiri 以虚拟时间推进定时器和设备事件，使驱动/中断处理路径可重放。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 目标。

## 功能清单

r[kernel-timers-events.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 虚拟时钟按执行的 MIR 基本块推进 | √ | 无 CLINT 时每个基本块推进一 tick，有 CLINT 时按 `basic_blocks_per_tick` 推进。 |
| CPU 全部等待时跳至最近可唤醒事件 | √ | 包括 CLINT 定时器或设备下一事件。 |
| RISC-V CLINT `mtime`、每 hart `mtimecmp` 和 `msip` | √ | 支持定时器与软件中断的基本寄存器语义。 |
| x86 TSC 读取及 CPUID 报告频率 | √ | TSC 与 KMiri 虚拟时钟对应，不是宿主真实 TSC。 |
| 按配置延迟完成设备请求/输入 | √ | 事件在虚拟时间到达时处理，可固定重放。 |
| x86 每 CPU 本地 APIC 定时器 | √ | 按初值和分频倒计时，支持单次与周期模式。 |
| x86 TSC-deadline 模式 | - | 当前 CPUID 不提供该特性，使用时会报告不支持。 |
| 真实墙钟、硬件周期精确计时和物理设备时序 | × | 目标是可复现的解释执行语义，不是 cycle-accurate 仿真。 |

## 事件执行语义

r[kernel-timers-events.event-semantics]

设备通过 `next_event` 告知下一次自主变化的虚拟时间，通过 `advance` 在当前时钟到达该时刻时完成动作。到期事件由解释器串行执行，[DMA 竞争检查](kernel-mmio-dma.md)仍将设备的访存与 CPU 线程分开记账。

时间模型适合驱动按时钟中断、超时或输入到达推进的内核路径，不适合验证真实频率、精确延迟分布或硬件总线时序。

## 源代码

r[kernel-timers-events.sources]

[KMiri 虚拟时钟][clock-code]、[CLINT][clint-code]、[本地 APIC][lapic]、[设备事件调度][bus-code]、[CPU 等待与事件跳进][scheduler-code]

[clock-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/clock.rs
[clint-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/clint.rs
[bus-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/bus.rs
[scheduler-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/concurrency/scheduler.rs

[lapic]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/lapic.rs
