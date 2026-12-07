# VirtIO 设备模拟

KMiri 当前通过 VirtIO MMIO v2 transport 与 split virtqueue 支持若干设备模型。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 目标。描述以设备实现子集为准，不意味着 VirtIO 规范所有 feature 都支持。

## 功能清单

r[kernel-virtio.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| VirtIO MMIO v2 基本寄存器与配置空间 | √ | 对设备窗口做 MMIO 分派，支持基本 status/feature/queue 配置。 |
| Split virtqueue 描述符链、available/used ring | √ | 通过 DMA 读写描述符、ring 和 buffer。 |
| VirtIO block | √ | 支持扇区读写；磁盘初始内容确定；请求可配置虚拟延迟。 |
| VirtIO RNG | √ | 填充设备可写 buffer，随机值取自 KMiri seed。 |
| VirtIO GPU | √ | 2D 命令、资源与 backing、scanout 更新；可产生图像输出。 |
| 空 VirtIO MMIO transport | √ | 可提供没有后端设备的 transport 模型。 |
| InterruptStatus/ACK 到 PLIC 或 I/O APIC 线路 | √ | 根据配置的 IRQ 连接到控制器；未连接时可轮询。 |
| 间接描述符、event index、queue reset 等 feature | - | 未建模特性不能被驱动接受使用。 |
| VirtIO GPU GET_EDID、cursor queue | - | 当前模型报告 unsupported。 |
| VirtIO GPU virgl/blob/3D | - | 当前模型主要是 2D 默认设备子集。 |
| 任意 VirtIO device ID 和任意 feature 完整模拟 | × | 需要单独设备模型；KMiri 不做通用 QEMU 仿真。 |

## 对测例的含义

r[kernel-virtio.test-implications]

VirtIO 驱动可以按正常寄存器和 queue 路径运行，设备模型再通过 DMA 检查 kernel 与 buffer 的交互。DMA 违规可以报告为设备来源的访问；驱动使用未建模 feature 则属于 unsupported。设备响应可能即时完成，也可能在虚拟时间延迟后完成，依具体模型和配置而定。

## 源代码

r[kernel-virtio.sources]

[VirtIO MMIO transport 与 split queue][virtio-mmio]、[VirtIO block][virtio-block]、[VirtIO RNG][virtio-rng]、[VirtIO GPU][virtio-gpu]、[设备总线注册][bus-code]

[virtio-mmio]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/virtio_mmio.rs
[virtio-block]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/virtio_blk.rs
[virtio-rng]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/virtio_rng.rs
[virtio-gpu]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/virtio_gpu.rs
[bus-code]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/bus.rs
