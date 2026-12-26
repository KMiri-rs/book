# 中断模拟

KMiri 不模拟任何一种真实的中断控制器。机器里只有三种中断：每个 CPU 的定时器、CPU 之间的核间中断、有编号的设备中断线。内核用原语设定时器、发核间中断、屏蔽和应答设备线，所有中断都进入内核登记的同一个入口。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 的目标。

## 功能清单

r[kernel-interrupts.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 每 CPU 的中断总开关 | √ | `irq_enable`、`irq_disable`、`irq_is_enabled`。开机时所有 CPU 都关着。 |
| 内核登记的中断入口 | √ | 整台机器一个，只管打断内核代码的中断，由 KMiri 在被打断的上下文里调用，内核自己的 Rust 处理路径随后照常执行。 |
| 定时器 | √ | 见[定时器与设备事件](kernel-timers-events.md)。 |
| 核间中断 | √ | 不带类型，重复发送合并成一次。要区分类型的内核在移植层放每 CPU 的位图。 |
| 设备中断线 | √ | 按电平处理：设备的中断状态不为 0 时有效。可以逐条屏蔽、应答。 |
| 设备中断送到非 0 号 CPU | × | 固定送 0 号 CPU，内核不能改；四个内核都是这样用的。 |
| 在 MIR 边界或指定程序点投递 | √ | 任何两条语句之间都可能来中断。默认只在基本块开头投递，是为了省时间；写 `[irq] unit = "statement"` 后每条语句之前都可能投递，也可用 `[[irq.inject]]` 指定程序点。 |
| 周期、固定计数、随机和定点注入 | √ | 只能让定时器提前到期，或者扣住真实发生的中断、到指定程序点再放，不能凭空产生中断。种子固定时可重放，覆盖仍受候选点和配置限制。 |
| 处理函数重新开中断后的嵌套 | √ | 进入时关中断。处理函数里自己打开后可以嵌套，见[解释器自测][nested]和[星绽 bottom half 用例][bh]。 |
| 中断返回时抢占 | √ | 处理函数里可以直接切换上下文，见[自测][switch]。 |
| 用户程序运行期间的中断 | √ | `user_step` 返回，说明是哪种中断；移植层直接调内核「从用户态进中断」的路径。 |
| 中断优先级和中断向量 | - | 同时有几个能投递时次序固定：核间中断、定时器、设备线按线号从小到大。 |
| 不可屏蔽中断和同步异常 | - | 用户程序的缺页有单独的返回路径，不走中断入口。 |
| APIC、IOAPIC、PLIC、CLINT 等真实控制器 | × | 它们的差别由各内核的移植层吸收。原生的控制器驱动和入口汇编不执行，里面的错误查不到。 |

## 解释

r[kernel-interrupts.interpretation]

模拟中断是为了让内核自己的中断处理、关中断的临界区、延后处理等 Rust 代码真的和被打断的代码交错执行，由 Miri 检查其中的内存安全和数据竞争。死锁和超时要和 Rust 的 UB 分开诊断。

设备中断线按电平处理，有两点和 QEMU 的 RISC-V 机器不同：驱动应答了线但不清设备的中断状态时，中断会反复进来；CPU 关着中断时驱动先清掉设备状态，那次中断就不来了。依据和例子见[设备中断线](kernel-interface-semantics.md#r-ifs.irq-line)。

计数、随机和定点注入（写法见[时间与中断注入](kernel-interface-semantics.md#r-ifs.config.irq)）只覆盖选中的交错。某个种子没有触发错误，只说明这份配置和这次交错没有发现问题。评估时应记录 CPU 数、种子、中断来源、注入方式，以及处理函数是否真的到达。

## 源代码

r[kernel-interrupts.sources]

[中断源、挂起与投递][irq]、[程序点注入][points]、[派发、停机与唤醒][scheduler]、[定点注入自测][point-uaf]、[不清设备状态的自测][not-cleared]

[irq]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/irq.rs
[points]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/irq_points.rs
[scheduler]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/concurrency/scheduler.rs
[nested]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/pass/kmiri/irq-nested-timer.rs
[bh]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/tests/irq-nested-bottom-half/src/lib.rs
[switch]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/pass/kmiri/irq-handler-switches-context.rs
[point-uaf]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/fail/kmiri/irq-point-in-block-uaf.rs
[not-cleared]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/pass/kmiri/irq-line-status-not-cleared.rs
