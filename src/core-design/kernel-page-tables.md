# 页表与地址翻译模拟

本文说明 KMiri 对页表路径提供的模拟范围。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 的目标；√ 仅代表对应子项，不等于完整硬件模型。

## 功能清单

r[kernel-page-tables.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 4 级页表遍历，每项 8 字节 | √ | KMiri 只认一种[页表格式](kernel-interface-semantics.md#r-ifs.page-table.format)，四个内核都一样，不随编译目标变。 |
| 4 KiB 页与大页地址翻译 | √ | 检查 present 位并计算最终物理地址。 |
| 每 CPU 独立页表根 | √ | 星绽与 DragonOS 用 `set_root_page_table` 切换当前 CPU 的根。从核启动时继承启动者的根。Tock 和 BlueOS 没有页表。 |
| 用户程序读写的权限与缺页 | √ | 逐级检查在场、用户态可访问和可写三位。不允许的访问由 `user_step` 作为缺页交给移植层处理。 |
| 可缺页的内核访存 | √ | 带非空 `fault` 的[拷贝、填充和两个原子原语](kernel-interface-semantics.md#r-ifs.bulk)检查映射及写权限，把缺页交还内核。 |
| 所有访存都触发硬件式缺页异常、完整的读写执行权限检查 | - | 内核的普通 Rust 访存只看有没有映射，不看可写位，也不会转入内核的缺页处理程序。 |
| 页表更新后的全部映射不变量检查 | - | 不验证内核维护的所有映射策略。 |
| 每 CPU 快表（TLB）与跨核失效 | √ | 配置 `[tlb]` 后观察[缓存的旧翻译](kernel-interface-semantics.md#r-ifs.page-table.tlb)。跨核通知、冲刷与同步由内核实现。 |
| 物理页状态与内核对象映射记账 | √ | 页账本与 Miri allocation 结合，检测页/对象生命周期相关访问问题；不替代页表权限模型。 |

## 解释

r[kernel-page-tables.interpretation]

启用分页时，解释器为内核提供启动页表。内核接管后，用当前 CPU 的根将虚拟地址翻译到物理页，再查找对应的 Miri 分配。内核的普通访问、允许缺页的访问和用户程序的访问分别走 `page_walk`、`translate` 和 `user_walk`，三条路径的权限检查不同。

`[tlb]` 为每个 CPU 缓存符合页表规则的翻译。启动页表的特殊映射不缓存，用户程序的访问直接查页表。设置根本身不冲刷缓存，由移植层按需调用 `tlb_flush_addr` 或 `tlb_flush_all`。其他 CPU 可能仍持有旧翻译，内核需要完成对应的远端失效。

使用过期表项仍会访问旧页帧。如果缓存后该帧已被回收，KMiri 报 `machine rule violation (translation)`，否则对该表项发出一次警告。模型不会主动淘汰表项。可对照[两个 CPU 上的独立缓存][per-cpu]和[旧页帧回收后的访问][freed]。

## 源代码

r[kernel-page-tables.sources]

[页表遍历][walk]、[当前 CPU 和页表根][phys]、[快表][tlb]、[用户程序的访问][user]、[星绽跨核失效测试][shootdown]

[walk]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/page_table.rs
[phys]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/physical_mem.rs
[tlb]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/tlb.rs
[user]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/shims/kmiri_user.rs
[per-cpu]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/pass/kmiri/smp-tlb-per-cpu.rs
[freed]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/fail/kmiri/tlb-stale-freed-frame.rs
[shootdown]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/tests/smp-tlb-shootdown/src/lib.rs
