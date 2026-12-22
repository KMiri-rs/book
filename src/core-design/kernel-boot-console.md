# 引导信息、控制台与关机

本页说明内核开机时从哪里得到机器的信息，怎样输出和输入文字，怎样结束运行。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 的目标。

## 功能清单

r[kernel-boot-console.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 内存图 | √ | 在[启动信息表](kernel-interface-semantics.md#r-ifs.boot-info)里，内容来自 `[[memory_map]]`。 |
| 命令行与初始内存盘 | √ | 同上，内容来自配置。 |
| 设备列表与 CPU 数 | √ | 同上。只认设备树的内核由移植层拼一棵，例如 [DragonOS][dos-dt]。 |
| 链接脚本里的符号和段 | √ | `[layout]` 给符号的地址，`[[link_section]]` 把一个段收成数组。 |
| 直接输出 | √ | 对[控制台寄存器](kernel-interface-semantics.md#r-ifs.console)做 volatile 写，一次一个字节，出现在 KMiri 的标准输出。只管输出，适合早期日志和 panic 信息。 |
| virtio 控制台 | √ | 走内核自己的驱动，有中断和输入，见 [VirtIO 设备](kernel-virtio.md)。 |
| 按时机给输入 | √ | 控制台和键盘的每段输入可以等某段文字出现之后、再过一段虚拟时间到达。 |
| 关机与退出码 | √ | `power_off(code)`，`code` 成为 KMiri 进程的退出码。约定见[关机](kernel-interface-semantics.md#r-ifs.power-off)。 |
| x86-64 目标的 `__cpuid_count`、`_rdtsc`、`_rdrand` | √ | 解释器认得这几个内建函数，四个内核的移植层都不用。 |
| ACPI 表、设备树、串口芯片 | × | 机器里没有。原生靠它们的地方由移植层改用上面这些。 |
| 执行 BIOS 或 UEFI 固件 | × | 内核从移植层的入口开始执行。 |
| 交互式终端 | × | 输入写在配置里，这样每次运行都相同。 |

## 源代码

r[kernel-boot-console.sources]

[引导信息][fi-boot]、[输出与关机][fi-output]、[找设备][fi-device]、[输入的时机][input]、[配置项][config]、[x86 内建函数][x86]

[fi-boot]: https://github.com/KMiri-rs/KMiri/blob/7be66f0510aa5778075501e3f57cb0da9998e739/src/shims/foreign_items.rs#L1216-L1259
[fi-output]: https://github.com/KMiri-rs/KMiri/blob/7be66f0510aa5778075501e3f57cb0da9998e739/src/shims/foreign_items.rs#L1064-L1098
[fi-device]: https://github.com/KMiri-rs/KMiri/blob/7be66f0510aa5778075501e3f57cb0da9998e739/src/shims/foreign_items.rs#L1099-L1126
[input]: https://github.com/KMiri-rs/KMiri/blob/7be66f0510aa5778075501e3f57cb0da9998e739/src/mirch/console_output.rs
[config]: https://github.com/KMiri-rs/KMiri/blob/7be66f0510aa5778075501e3f57cb0da9998e739/src/mirch/config_toml.rs
[x86]: https://github.com/KMiri-rs/KMiri/blob/7be66f0510aa5778075501e3f57cb0da9998e739/src/intrinsics/x86/mod.rs
[dos-dt]: https://github.com/KMiri-rs/DragonOS/blob/da3a6bb5fd4e9ea1b0a2fdc29955b8d9f2218c5c/kernel/src/arch/kmiri/init/device_tree.rs
