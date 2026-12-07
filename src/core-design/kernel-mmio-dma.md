# MMIO、设备总线与 DMA

MMIO 是 CPU 对设备寄存器的访问；DMA 是设备按物理地址读写 RAM。两者经过不同路径，诊断语义也不同。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 目标。

## 功能清单

r[kernel-mmio-dma.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 配置设备物理地址窗口并统一查找/分派 | √ | 仅注册到配置中的设备参与总线分派。 |
| CPU volatile load/store 访问 MMIO | √ | 有页表时先翻译地址，再按物理设备窗口分派。 |
| `kern_miri_mmio_read/write` 整数访问非 RAM 物理地址 | √ | 作为内核显式 MMIO shim 入口。 |
| 检查越界窗口、非法访问宽度/类型 | √ | 未建模行为会明确报告 unsupported。 |
| DMA 按物理地址读写 RAM 中的 Miri allocation | √ | 通过 Miri 访存检查；覆盖 allocation 边界、初始化、mutability 与 aliasing 等。 |
| DMA 写只读对象、越界或违反借用规则时诊断 | √ | 错误上下文会注明设备地址及 DMA 来源。 |
| DMA 读取未初始化内存 | - | 当前报告 unsupported，不能把读取结果当作任意硬件值继续执行。 |
| DMA 操作时 CPU 对相同 allocation 的并行 race 检测 | - | DMA 在触发它的 CPU 解释器上下文同步执行，没有独立设备线程；未类型化页上的 DMA 也不做数据竞争检查。 |
| 任意硬件、通用 QEMU 设备树/总线仿真 | × | 只实现 KMiri 源码中列出的设备模型和语义子集。 |

## MMIO 访问流程

r[kernel-mmio-dma.mmio-access]

CPU 的 volatile 访问经 KMiri volatile shim 检查是否命中设备；或者内核调用 `kern_miri_mmio_read/write`。命中窗口后，bus 将请求交给具体设备的 `access` 实现。窗口外的地址不会自动变成一个有完整语义的设备；之后按 RAM、伪物理内存或 floating-bus 路径处理。

因此，MMIO 支持的是“明确建模的寄存器行为”，不是让任意内存映射硬件都能运行。驱动触及未建模寄存器、特性或访问形式时，应将 unsupported 与内核 UB 分开记录。

## DMA 访问流程与检查

r[kernel-mmio-dma.dma-checking]

设备按物理地址读写 RAM 时，DMA 模块把地址转换到 KMiri 伪物理内存中的目标分配，并通过 Miri 的 allocation 访存逻辑执行操作。设备不持有 Rust 指针；KMiri 会按需 expose 对象以便做借用检查。对可识别的 Rust allocation，设备写入只读 static、已释放对象或越界位置可以产生与普通访存一致的诊断。

设备事件触发 DMA 时，操作在事件到期那一刻的活跃 CPU 解释器上下文中进行。它不模拟独立硬件 agent 与 CPU 真正并发执行，也不能据此验证 device/CPU 同时读写的完整竞态语义。未初始化 DMA 读当前不支持。

## 源代码

r[kernel-mmio-dma.sources]

[KMiri 设备总线与 MMIO 分派][bus-code]、[DMA 读写与 allocation 检查][dma-code]、[volatile 访问入口][volatile-code]、[设备来源诊断][diagnostics-code]

[bus-code]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/bus.rs
[dma-code]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/dma.rs
[volatile-code]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/intrinsics/mod.rs
[diagnostics-code]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/diagnostics.rs
