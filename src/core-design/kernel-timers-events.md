# 定时器与设备事件

整台机器一个虚拟时钟，以纳秒计。定时器和设备都按它动作，与宿主机的真实时间无关，所以同一份配置每次运行结果相同。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 的目标。

## 功能清单

r[kernel-timers-events.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 虚拟时间 | √ | 从开机起只增不减，内核用 `time_now` 读。任一 CPU 每执行一个 MIR 基本块，加上 `[clock]` 的 `nanos_per_basic_block`（默认 1 纳秒）。 |
| 所有 CPU 都停着时跳到下一个事件 | √ | 定时器到期、设备完成、键盘或控制台的下一次输入、用户程序计算结束。 |
| 每 CPU 一个定时器 | √ | `timer_set(deadline)` 设绝对时间。到期后一直挂起，直到内核改设更晚的时间或取消。 |
| 周期模式 | - | 周期时钟由移植层在处理函数里设下一次到期时间实现。 |
| 让定时器提前到期 | √ | `[irq]` 的周期、固定计数、随机和定点注入都可以。时间一起拨到到期时刻，内核读到的时钟和中断一致。 |
| 按配置延迟完成设备请求和输入 | √ | 到达指定的虚拟时间时处理，可重放。 |
| 墙上时间 | - | 内核读不到当前日期。 |
| 按周期计时、真实设备的时序 | × | 目标是可复现的执行，虚拟时间不反映真实快慢。 |

## 事件怎样执行

r[kernel-timers-events.event-semantics]

设备告诉 KMiri 自己下一次变化的时间，时钟走到那里时 KMiri 让它动作。到期的事件逐个执行，[数据竞争检查](kernel-interface-semantics.md#r-ifs.race)仍把设备访问内存和内核的执行分开记账。

所有 CPU 都停着、又没有任何将来的事件时，运行结束并报 `all started CPUs are halted and no interrupt can wake them`。空闲的内核跑到最后常见这一行，它不是 UB，但也不等于测试通过。

时间模型适合检查由时钟中断、超时或输入推动的内核路径，不适合验证真实频率、精确延迟或总线时序。

## 源代码

r[kernel-timers-events.sources]

[虚拟时钟][clock]、[定时器][irq]、[设备事件][bus]、[停机与时间跳进][scheduler]、[电平定时器自测][level]、[提前到期自测][early]

[clock]: https://github.com/KMiri-rs/KMiri/blob/dc4508ff770634b15c8954d288aa52195927c827/src/mirch/clock.rs
[irq]: https://github.com/KMiri-rs/KMiri/blob/dc4508ff770634b15c8954d288aa52195927c827/src/mirch/irq.rs
[bus]: https://github.com/KMiri-rs/KMiri/blob/dc4508ff770634b15c8954d288aa52195927c827/src/mirch/bus.rs
[scheduler]: https://github.com/KMiri-rs/KMiri/blob/dc4508ff770634b15c8954d288aa52195927c827/src/concurrency/scheduler.rs
[level]: https://github.com/KMiri-rs/KMiri/blob/dc4508ff770634b15c8954d288aa52195927c827/tests/pass/kmiri/timer-level.rs
[early]: https://github.com/KMiri-rs/KMiri/blob/dc4508ff770634b15c8954d288aa52195927c827/tests/pass/kmiri/timer-expires-early.rs
