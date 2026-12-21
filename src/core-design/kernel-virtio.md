# VirtIO 设备模拟

KMiri 当前通过 VirtIO MMIO v2、现代 PCI 传输和共享的 split virtqueue 支持若干设备模型。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 目标。描述以设备实现子集为准，不意味着 VirtIO 规范所有 feature 都支持。

## 功能清单

r[kernel-virtio.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| VirtIO MMIO v2 基本寄存器与配置空间 | √ | 对设备窗口做 MMIO 分派，支持基本 status/feature/queue 配置。 |
| 现代 VirtIO PCI 与 MSI-X | √ | 队列和配置变更可使用 MSI-X 向量，未模拟传统 INTx。 |
| Split virtqueue 描述符链、available/used ring | √ | 通过 DMA 读写描述符、ring 和 buffer。 |
| VirtIO block | √ | 支持扇区读写；磁盘初始内容确定；请求可配置虚拟延迟。 |
| VirtIO RNG | √ | 填充设备可写 buffer，随机值取自 KMiri seed。 |
| VirtIO GPU | √ | 2D 命令、资源与 backing、scanout 更新；可产生图像输出。 |
| VirtIO console | √ | MMIO 或 PCI，支持单端口输入与输出，不支持协商多端口。 |
| VirtIO keyboard | √ | MMIO 或 PCI，使用事件队列和状态队列。 |
| VirtIO net | √ | MMIO 或 PCI，接收、发送和控制队列，限设备模型支持的特性。 |
| 空 VirtIO MMIO transport | √ | 可提供没有后端设备的 transport 模型。 |
| InterruptStatus/ACK 到 PLIC 或 I/O APIC 线路 | √ | 根据配置的 IRQ 连接到控制器；未连接时可轮询。 |
| 间接描述符与 event index | √ | 按设备协商。对照 [RNG 间接描述符][indirect]与[块设备未协商时的诊断][unaccepted]。 |
| 单队列复位 | - | 不要从可协商的特性位推断寄存器操作已建模。例如 PCI queue reset 会报告 unsupported。 |
| VirtIO GPU GET_EDID、cursor queue | - | 当前模型报告 unsupported。 |
| VirtIO GPU virgl/blob/3D | - | 当前模型主要是 2D 默认设备子集。 |
| 任意 VirtIO device ID 和任意 feature 完整模拟 | × | 需要单独设备模型；KMiri 不做通用 QEMU 仿真。 |

## 对测例的含义

r[kernel-virtio.test-implications]

VirtIO 驱动可以按正常寄存器和 queue 路径运行，设备模型再通过 DMA 检查 kernel 与 buffer 的交互。DMA 违规可以报告为设备来源的访问；驱动使用未建模 feature 则属于 unsupported。设备响应可能即时完成，也可能在虚拟时间延迟后完成，依具体模型和配置而定。

## 源代码

r[kernel-virtio.sources]

[共享队列及协商][core]、[MMIO][virtio-mmio]、[PCI][pci]、[控制台][console]、[键盘][kbd]、[网络][net]、[VirtIO block][virtio-block]、[VirtIO RNG][virtio-rng]、[VirtIO GPU][virtio-gpu]、[设备总线注册][bus-code]

[virtio-mmio]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/virtio_mmio.rs
[virtio-block]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/virtio_blk.rs
[virtio-rng]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/virtio_rng.rs
[virtio-gpu]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/virtio_gpu.rs
[bus-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/bus.rs

[core]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/virtio.rs
[pci]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/virtio_pci.rs
[console]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/virtio_console.rs
[kbd]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/virtio_input.rs
[net]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/virtio_net.rs
[indirect]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/tests/pass/kmiri/virtio-rng-indirect.rs
[unaccepted]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/tests/fail/kmiri/virtio-blk-indirect-not-accepted.rs
