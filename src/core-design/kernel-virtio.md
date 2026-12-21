# VirtIO 设备模拟

机器里的设备只有 virtio 一族，都接在 virtio-mmio 上（VIRTIO 1.3 的第 2 版寄存器布局）。内核原有的 virtio 驱动照常运行，设备对请求的答复以 QEMU 为准。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 的目标。

## 功能清单

r[kernel-virtio.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| virtio-mmio 寄存器与配置空间 | √ | 协商状态和特性、设置队列、中断状态与应答。 |
| Split virtqueue | √ | 描述符表和两个环都通过 DMA 读写，描述符写错会报出来。 |
| 间接描述符与 event index | √ | 按设备协商，块设备不提供。对照 [RNG 间接描述符][indirect]与[块设备未协商时的诊断][unaccepted]。 |
| 中断 | √ | 中断状态接到配置给的[中断线](kernel-interrupts.md)，也可以轮询。 |
| 块设备 | √ | 读写、`FLUSH`、取磁盘名。请求可以任意拆成描述符。`file` 指定磁盘的初始内容，写入只留在内存里，不改文件。`delay` 让请求过一段虚拟时间再完成。 |
| 控制台 | √ | 一个端口的输入和输出。驱动接受多端口特性时报不支持。 |
| 键盘 | √ | 事件队列和状态队列，按配置在指定时机按键。 |
| 网卡 | √ | 收、发和控制队列。对端是把帧送回来的回环，或者什么都不接。 |
| 随机数 | √ | 随机值由 `-Zmiri-seed` 决定。 |
| 显卡 | √ | 2D 命令、资源、画面输出，可把画面存成文件。 |
| 空插槽 | √ | 设备号读出 0，驱动照常跳过。 |
| 单队列复位 | - | 有的设备和 QEMU 一样提供这个特性，驱动真的去复位一个队列时报不支持。 |
| 显卡的 `GET_EDID`、光标队列、3D | - | 前两个报不支持，3D 特性不提供。 |
| virtio-pci、MSI-X、传统（legacy）接口 | × | 机器只有 virtio-mmio。 |
| 其它 virtio 设备和特性 | × | 需要单独的设备模型。 |

各设备怎么写进配置，见[设备](kernel-interface-semantics.md#r-ifs.config.device)。

## 和 QEMU 对照

r[kernel-virtio.qemu]

内核的驱动平时在 QEMU 上开发和测试，所以设备模型跟 QEMU 走。解释器仓的 [`dev/qemu-reference`][qemu-ref] 里有一组裸机小程序，在真 QEMU（10.2.1）上对设备做一串固定的访问并打印读到的值，KMiri 的自测做同样的访问，输出必须逐行相同。现在有 7 组，覆盖寄存器、块设备、控制台、网卡、显卡和键盘。它只说明这些访问一致，不说明没比过的访问。

有意和 QEMU 不同的地方：

- 块设备没有提供 QEMU 默认有的 `DISCARD`、`WRITE_ZEROES`、间接描述符等特性，驱动按最简单的方式使用它。
- QEMU 放过、但 virtio 规范不允许的做法，KMiri 会报，例如队列大小不是 2 的幂。

完整清单见该目录的 README。

## 对测试的含义

r[kernel-virtio.test-implications]

驱动按正常的寄存器和队列路径运行，设备访问内核内存时按 [DMA 规则](kernel-mmio-dma.md)检查。违反规则的访问会注明是设备做的。驱动用到没有建模的特性时报不支持，不说明内核对错。

## 源代码

r[kernel-virtio.sources]

[队列与协商][core]、[virtio-mmio][mmio]、[空插槽][empty]、[块设备][blk]、[控制台][console]、[键盘][input]、[网卡][net]、[随机数][rng]、[显卡][gpu]

[core]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/mirch/virtio.rs
[mmio]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/mirch/virtio_mmio.rs
[empty]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/mirch/virtio_mmio_empty.rs
[blk]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/mirch/virtio_blk.rs
[console]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/mirch/virtio_console.rs
[input]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/mirch/virtio_input.rs
[net]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/mirch/virtio_net.rs
[rng]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/mirch/virtio_rng.rs
[gpu]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/src/mirch/virtio_gpu.rs
[indirect]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/tests/pass/kmiri/virtio-rng-indirect.rs
[unaccepted]: https://github.com/KMiri-rs/KMiri/blob/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/tests/fail/kmiri/virtio-blk-indirect-not-accepted.rs
[qemu-ref]: https://github.com/KMiri-rs/KMiri/tree/5bbf41bb59e9268d339e0b36fdbf507e87dc4222/dev/qemu-reference
