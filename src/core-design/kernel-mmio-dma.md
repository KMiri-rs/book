# MMIO、设备总线与 DMA

MMIO 是 CPU 对设备寄存器的访问；DMA 是设备按物理地址读写 RAM。两者经过不同路径，诊断语义也不同。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 目标。

## 功能清单

r[kernel-mmio-dma.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 配置设备物理地址窗口并统一查找/分派 | √ | 仅注册到配置中的设备参与总线分派。 |
| CPU volatile load/store 访问 MMIO | √ | 有页表时先翻译地址，再按物理设备窗口分派。 |
| x86 端口 I/O | √ | `kern_miri_port_read` 与 `kern_miri_port_write` 按端口号分派。 |
| 检查越界窗口、非法访问宽度/类型 | √ | 未建模行为会明确报告 unsupported。 |
| DMA 按物理地址读写 RAM 中的 Miri allocation | √ | 通过 Miri 访存检查；覆盖 allocation 边界、初始化、mutability 与 aliasing 等。 |
| DMA 写只读对象、越界或违反借用规则时诊断 | √ | 错误上下文会注明设备地址及 DMA 来源。 |
| DMA 读取未初始化内存 | - | 当前报告 unsupported，不能把读取结果当作任意硬件值继续执行。 |
| DMA 范围与方向检查 | √ | 检查设备是否访问了仍在交接期内且方向允许的内存。 |
| DMA 与 CPU 数据竞争检查 | √ | 设备共同作为独立于各线程的一方记账。裸页不检查数据竞争。 |
| 任意硬件、通用 QEMU 设备树/总线仿真 | × | 只实现 KMiri 源码中列出的设备模型和语义子集。 |

## MMIO 访问流程

r[kernel-mmio-dma.mmio-access]

CPU 用原生 volatile 读写 MMIO。解释器检查翻译后的物理地址是否命中已注册的设备窗口。命中窗口后，总线将请求交给具体设备的 `access` 实现。窗口以外的访问按内存或无设备响应的地址处理。

驱动触及未建模寄存器、特性或访问形式时，应将 unsupported 与内核 UB 分开记录。

## DMA 访问流程与检查

r[kernel-mmio-dma.dma-checking]

驱动在交出缓冲区时调用 `kern_miri_dma_map(ptr, len, direction)` 暴露指针来源。方向按设备视角编码，0 只读，1 只写，2 双向。收回时用 `kern_miri_dma_unmap(ptr, len)`。越界、方向错误或收回后仍访问都会报 UB。读取未初始化数据则报告 unsupported。

设备事件由解释器串行处理。数据竞争检测把所有设备合为独立的一方，设备访问按非原子读写记账。交出缓冲区和写 DMA 设备寄存器建立从线程到设备的同步，收回、读寄存器和 CPU 接收中断建立反向同步。线程对已交出内存的 volatile 或原子访问还会双向同步。普通读写若缺少同步，仍可能与设备发生数据竞争。

该模型不区分各设备的同步关系，某设备的中断可能掩盖另一设备上的竞争。对照[有同步的访问][sync]与[未同步的设备读][race]，并参阅[内核之外的访问者](kernel-interface.md#r-iface.external)。

## 源代码

r[kernel-mmio-dma.sources]

[KMiri 设备总线与 MMIO 分派][bus-code]、[DMA 读写与 allocation 检查][dma-code]、[volatile 访问入口][volatile-code]、[设备来源诊断][diagnostics-code]

[bus-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/bus.rs
[dma-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/dma.rs
[volatile-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/intrinsics/mod.rs
[diagnostics-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/diagnostics.rs

[sync]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/tests/pass/kmiri/dma-map-synchronized.rs
[race]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/tests/fail/kmiri/dma-map-race-read.rs
