# 中断模拟

这里按当前解释器的派发路径说明可用能力。`√` 为已实现的子集，`-` 为未实现，`×` 为建模范围之外。[v2 设计记录][interrupt-v2]中的开发分支结论有独立的版本背景。

## 功能清单

r[kernel-interrupts.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 每 CPU IRQ enabled、屏蔽和 pending 状态 | √ | KMiri 为模拟 CPU 维护中断状态。 |
| MIR 边界与程序点派发 | √ | 默认在基本块边界，可改为语句或 terminator 前，也可用 `[[irq.inject]]` 选择程序点。 |
| 调用内核注册的 trap/IRQ 入口 | √ | 让内核的 Rust 中断路径在解释器中运行。 |
| 周期、固定点、随机及测试指定 IRQ | √ | 固定种子可重放随机决策；覆盖仍受候选点和配置限制。 |
| 基础 IPI 目标队列与唤醒 | √ | 目标 CPU 有待处理 IPI；不等于完整 APIC 消息语义。 |
| PLIC 外部中断 | √ | 当前 PLIC 模型只支持 CPU 0 target/context。 |
| I/O APIC 基础路由 | √ | 仅支持模型覆盖的路由子集。 |
| 处理程序重新开中断后的嵌套派发 | √ | 进入时关中断并保存被打断的栈深。重新开中断后可以嵌套，见[嵌套定时中断][nested]与[星绽 bottom half 用例][bh]。 |
| 完整 x86 优先级与 EOI 状态机 | - | 先取队列中首个可投递事件，再看电平源。当前 LAPIC 不跟踪正在服务的向量，ISR 读为 0，写 EOI 无效果。 |
| 用户脚本运行期间的中断 | √ | `user_step` 可提前返回，由移植层从保存的用户上下文进入内核中断路径。 |
| NMI 与同步异常作为普通 IRQ 注入 | - | 用户脚本缺页有单独的返回路径。 |
| I/O APIC level-triggered、logical destination、所有 delivery mode、interrupt remapping | - | 仅实现设备 IRQ 路由子集。 |
| 真实机器指令粒度/周期精确中断及完整物理控制器仿真 | × | KMiri 是确定性解释执行模型，不以硬件周期精确复刻为目标。 |

## 解释

r[kernel-interrupts.interpretation]

中断模拟的主要用途是让原生内核 handler、guard、top half 等 Rust 代码在 Miri 抽象机下运行，从而检查其中的内存安全和数据竞争问题。死锁和超时需要与 Rust UB 分开诊断。当前模型无法通过 ISR 和 EOI 验证内核是否遗漏中断应答。

[计数与定点注入](kernel-interface.md#r-iface.irq-injection)只覆盖选中的交错。某个 seed 未触发错误，只说明该配置和交错未发现问题。评估时应记录 CPU 数、seed、IRQ 向量/来源、注入策略和 handler 是否实际到达。

## 源代码

r[kernel-interrupts.sources]

[待投递事件与定时器][machine]、[本地 APIC][lapic]、[KMiri IRQ 调度与派发][irq-scheduler]、[KMiri I/O APIC 模型][ioapic-code]、[KMiri PLIC 模型][plic-code]、[interrupt/v2 设计与进展][interrupt-v2]

[irq-scheduler]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/concurrency/scheduler.rs
[ioapic-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/ioapic.rs
[plic-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/plic.rs
[interrupt-v2]: https://github.com/KMiri-rs/book/blob/ce33297a96a1c232e5b227b340d17de50310dccc/src/interrupt/v2.md

[machine]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/machine.rs
[lapic]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/lapic.rs
[nested]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/tests/pass/kmiri/irq-nested-timer.rs
[bh]: https://github.com/TongmingLAIC/KMiri-rs/blob/fdac11c7356f33fa173c9fa8f0e865ccdc3102be/tests/irq-nested-bottom-half/src/lib.rs
