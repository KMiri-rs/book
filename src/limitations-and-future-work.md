# 局限性与未来工作

## 当前局限

这里只列最主要的几条。各条的细节，以及和真机不同的地方，见[接口的局限](core-design/kernel-interface-semantics.md#r-ifs.limits)。

* **汇编和外部代码**。移植层用 Rust 或[原语](core-design/kernel-interface.md)表达必要效果。没有被解释的汇编、C 函数内部和用户机器码不在 Miri 的检查范围内。原生架构层整个由移植层代替，它里面的中断控制器和定时器驱动也不执行。
* **设备和内存保护**。KMiri 支持选定的[设备和 DMA](core-design/kernel-mmio-dma.md)、[VirtIO](core-design/kernel-virtio.md) 与[页表](core-design/kernel-page-tables.md)语义。具体覆盖取决于机器描述、访问路径和设备协商结果。
* **执行覆盖**。单次执行只覆盖实际到达的路径与 CPU 交错。设备之间共用一份竞争检测状态，裸页上的访问不查数据竞争，都可能漏报。

## 未来计划

* 与 fuzzing 结合，提高路径覆盖。
* 增强并发调度探索策略。
* 扩展更多内核架构支持。
