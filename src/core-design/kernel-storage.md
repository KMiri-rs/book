# Flash 与块存储设备

本页记录 KMiri 的 CFI flash 和 VirtIO block 存储模型范围。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 目标。

## 功能清单

r[kernel-storage.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| VirtIO block sector read/write | √ | 512-byte sector；请求通过 VirtIO queue 和 DMA buffer 完成。 |
| VirtIO block 初始镜像 | √ | 可用 `file` 加载原始磁盘镜像。写入留在内存，不回写镜像。 |
| VirtIO block 可配置虚拟延迟 | √ | 支持即时或延迟完成，不模拟物理磁盘时延分布。 |
| Intel CFI flash 读数组与状态寄存器 | √ | flash 数组由配置的内存区域/镜像提供。 |
| CFI 单字编程和块擦除 | √ | 设备写入通过 KMiri 内存检查路径。 |
| CFI device ID/query/block lock/buffered program | - | 未建模并报告 unsupported。 |
| CFI 修改后写回镜像文件 | - | 模型不把运行中修改持久化到文件。 |
| 完整磁盘控制器、文件系统或任意 flash 芯片仿真 | × | KMiri 提供设备级测试所需的指定子集，不代替 QEMU。 |

## 源代码

r[kernel-storage.sources]

[VirtIO block 模型][virtio-block]、[CFI flash 模型][pflash-code]、[DMA 内存操作][dma-code]

[virtio-block]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/virtio_blk.rs
[pflash-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/pflash_cfi01.rs
[dma-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/dma.rs
