# 中断模拟

本文区分当前源码可确认的基础 IRQ 能力与 `interrupt/v2` 设计文档记录的开发分支能力。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 目标。`√*` 表示设计文档报告开发分支已完成/验证，但不能据此认定当前 checkout 中所有相关路径均已合入。

## 功能清单

r[kernel-interrupts.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 每 CPU IRQ enabled、屏蔽和 pending 状态 | √ | KMiri 为模拟 CPU 维护中断状态。 |
| 基本块边界的 IRQ 候选点与派发 | √ | 注入粒度是 MIR 基本块边界，不是每条机器指令。 |
| 调用内核注册的 trap/IRQ 入口 | √ | 让内核的 Rust 中断路径在解释器中运行。 |
| 周期、固定点、随机及测试指定 IRQ | √ | 固定种子可重放随机决策；覆盖仍受候选点和配置限制。 |
| 基础 IPI 目标队列与唤醒 | √ | 目标 CPU 有待处理 IPI；不等于完整 APIC 消息语义。 |
| PLIC 外部中断 | √ | 当前 PLIC 模型只支持 CPU 0 target/context。 |
| I/O APIC 基础路由 | √ | 仅支持模型覆盖的路由子集。 |
| x86 向量优先级、active/pending/EOI 和嵌套派发 | √* | `interrupt/v2` 描述并验证了两层嵌套等开发分支场景；当前本地调度路径仍有派发抑制条件，需逐项核实合入状态。 |
| 中断返回前执行 bottom half | √* | v2 报告原生 trap 路径；不代表其他 bottom-half 时机均覆盖。 |
| task-context guard 释放和 softirq 专用线程中的 bottom half 时机 | - | v2 文档将这两类路径列为未覆盖。 |
| 用户态中断、NMI、同步异常（如缺页）作为普通 IRQ 注入 | - | 不是当前普通 IRQ 注入路径。 |
| I/O APIC level-triggered、logical destination、所有 delivery mode、interrupt remapping | - | 仅实现设备 IRQ 路由子集。 |
| 真实机器指令粒度/周期精确中断及完整物理控制器仿真 | × | KMiri 是确定性解释执行模型，不以硬件周期精确复刻为目标。 |

## 解释

r[kernel-interrupts.interpretation]

中断模拟的主要用途是让原生内核 handler、guard、top half 等 Rust 代码在 Miri 抽象机下运行，从而检查其中的内存安全和数据竞争问题。死锁、漏发 EOI、超时等协议或活性问题可以作为诊断现象，但不能自动当作 Rust UB。

注入不是穷举。某个 seed 未触发错误，只说明该配置和交错未发现问题。评估时应记录 CPU 数、seed、IRQ 向量/来源、注入策略和 handler 是否实际到达。

## 源代码

r[kernel-interrupts.sources]

[KMiri IRQ 调度与派发][irq-scheduler]、[KMiri I/O APIC 模型][ioapic-code]、[KMiri PLIC 模型][plic-code]、[interrupt/v2 设计与进展][interrupt-v2]

[irq-scheduler]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/concurrency/scheduler.rs
[ioapic-code]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/ioapic.rs
[plic-code]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/plic.rs
[interrupt-v2]: https://github.com/KMiri-rs/book/blob/ce33297a96a1c232e5b227b340d17de50310dccc/src/interrupt/v2.md
