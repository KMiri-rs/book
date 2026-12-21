# 平台固件与 CPU 特性

本页列出 KMiri 提供给内核启动和架构代码的 ACPI/CPU 特性子集。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 目标。

## 功能清单

r[kernel-platform-cpu.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 按配置生成 ACPI RSDP、FADT、MADT | √ | 描述模拟 CPU/APIC 和 I/O APIC 的必要信息，不是完整固件。 |
| MCFG 与 HPET 表 | √ | 按 `[pci]` 和 `[hpet]` 描述对应设备。 |
| 每 CPU 寄存器文件 | √ | `[[cpu_reg]]` 可指定初值。读写只保存数值，CR3 切换走专用页表根原语。 |
| 有限 CPUID leaves / feature bits | √ | 暴露的是 KMiri 模型支持的 CPU 特性集合。 |
| TSC 与 RDRAND 指令/结果接入 | √ | TSC 读取虚拟时钟；随机结果使用解释器随机源。 |
| 完整 BIOS/UEFI 固件执行 | × | KMiri 不运行 firmware binary。 |
| 任意 CPUID leaf 和完整 x86 CPU 指令集仿真 | × | 只提供内核接入需要的有限特性。 |

## 源代码

r[kernel-platform-cpu.sources]

[寄存器文件][regs]、[ACPI 表生成][acpi-code]、[CPUID 模型][cpuid-code]、[x86 TSC/RDRAND intrinsic 接入][x86-intrinsics]

[acpi-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/acpi.rs
[cpuid-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/cpuid.rs
[x86-intrinsics]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/intrinsics/x86/mod.rs

[regs]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/cpu_regs.rs
