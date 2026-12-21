# 页表与地址翻译模拟

本文说明 KMiri 对页表路径提供的模拟范围。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 的目标；√ 仅代表对应子项，不等于完整硬件模型。

## 功能清单

r[kernel-page-tables.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 4 级页表遍历，8 字节 PTE | √ | 按 x86-64 风格页表读取各级项。 |
| 4 KiB 页与大页地址翻译 | √ | 检查 present 位并计算最终物理地址。 |
| 每 CPU 独立页表根 | √ | 星绽与 DragonOS 用 `kern_miri_set_root_page_table` 切换当前 CPU 的根。从核启动时继承启动者的根。 |
| 用户脚本读写权限与缺页 | √ | `user_walk` 逐级检查 present、用户位及写权限。缺页与保护错误由 `user_step` 交给移植层处理。 |
| 可缺页的内核访存 | √ | 带非空 `fault` 的拷贝、填充和指定原子操作检查映射及写权限，把错误交还内核。 |
| 所有访存都触发硬件式缺页异常、完整 R/W/X 权限检查 | - | 普通 Rust 访存不会自动转入内核缺页处理程序。 |
| 页表更新后的全部映射不变量检查 | - | 不验证内核维护的所有映射策略。 |
| 每 CPU TLB 与跨核失效 | √ | 配置 `[tlb]` 后观察缓存的旧翻译。跨核通知、刷新与同步由内核实现。 |
| 物理页状态与内核对象映射记账 | √ | 页账本与 Miri allocation 结合，检测页/对象生命周期相关访问问题；不替代页表权限模型。 |

## 解释

r[kernel-page-tables.interpretation]

启用分页时，解释器为内核提供启动页表。内核接管后，用当前 CPU 的根将虚拟地址翻译到物理页，再查找对应的 Miri 分配。内核的普通访问、允许缺页的访问和脚本用户访问分别走 `page_walk`、`translate` 和 `user_walk`，三条路径的权限检查不同。

`[tlb]` 为每个 CPU 缓存符合硬件页表规则的翻译。启动页表的特殊映射不缓存，用户脚本直接查页表。设置根本身不刷新缓存，移植层按架构语义调用 `kern_miri_tlb_flush_addr` 或 `kern_miri_tlb_flush_all`。其他核可能仍持有旧翻译，内核需要完成对应的远端失效。

使用过期表项仍会访问旧页帧。如果缓存后该帧已被回收，KMiri 报 UB，否则对该表项发出一次警告。模型不会主动淘汰表项。可对照[两个 CPU 上的独立缓存][per-cpu]和[旧页帧回收后的访问][freed]。

## 源代码

r[kernel-page-tables.sources]

[页表遍历][walk]、[当前 CPU 和页表根][phys]、[快表][tlb]、[用户脚本][user]、[星绽跨核失效测试][shootdown]

[walk]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/page_table.rs
[phys]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/physical_mem.rs
[tlb]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/tlb.rs
[user]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/shims/kmiri_user.rs
[per-cpu]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/tests/pass/kmiri/smp-tlb-per-cpu.rs
[freed]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/tests/fail/kmiri/tlb-stale-freed-frame.rs
[shootdown]: https://github.com/TongmingLAIC/KMiri-rs/blob/fdac11c7356f33fa173c9fa8f0e865ccdc3102be/tests/smp-tlb-shootdown/src/lib.rs
