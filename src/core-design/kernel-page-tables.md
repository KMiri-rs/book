# 页表与地址翻译模拟

本文说明 KMiri 对页表路径提供的模拟范围。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 的目标；√ 仅代表对应子项，不等于完整硬件模型。

## 功能清单

r[kernel-page-tables.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 4 级页表遍历，8 字节 PTE | √ | 按 x86-64 风格页表读取各级项。 |
| 4 KiB 页与大页地址翻译 | √ | 检查 present 位并计算最终物理地址。 |
| Asterinas 当前页表根切换 | √ | 内核通过 KMiri shim 设置/切换当前根。 |
| 页表权限检查（R/W/X、用户/特权） | - | 当前翻译不执行完整访问权限判定。 |
| 缺页异常进入内核 page-fault handler | - | 翻译失败不等同于硬件缺页路径；不能用来验证缺页处理。 |
| 页表更新后的映射不变量检查 | - | 不验证内核维护的映射策略与全局一致性。 |
| TLB、失效指令及跨 CPU TLB shootdown | - | 不缓存翻译，也不模拟失效和 shootdown 竞态。 |
| 每 CPU 独立页表根 | - | 当前模型不提供 per-CPU CR3/root 语义。 |
| 物理页状态与内核对象映射记账 | √ | 页账本与 Miri allocation 结合，检测页/对象生命周期相关访问问题；不替代页表权限模型。 |

## 解释

r[kernel-page-tables.interpretation]

KMiri 的页表模拟主要用于把内核虚拟地址访问关联到伪物理内存和对应的 Miri allocation，使 Rust 抽象机能继续检查初始化、边界、借用和数据竞争。它不模拟完整 MMU，因此页表相关测试只有在不依赖缺失权限、缺页、TLB 或每 CPU 根语义时，才能据此判断行为。

页状态和对象生命周期是相邻但不同的机制：物理页可记录 `Unused`、`Untyped`、`Typed` 等状态；Asterinas 还可通过 shim 同步 heap slot 生命周期。后者可让 Miri 识别 slot 释放后的悬空访问，但不意味着页表模拟增加了权限检查。

## 源代码

r[kernel-page-tables.sources]

[KMiri 页表遍历实现][page-table-code]、[物理页和地址映射][physical-memory-code]、[Asterinas Miri 架构接入][asterinas-miri-arch]

[page-table-code]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/page_table.rs
[physical-memory-code]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/physical_mem.rs
[asterinas-miri-arch]: https://github.com/KMiri-rs/asterinas/blob/f1c77e7827f9c7fe256ce73dea0bed2a1d70a13b/ostd/src/arch/miri/mod.rs
