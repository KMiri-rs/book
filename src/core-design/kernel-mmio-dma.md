# MMIO、设备总线与 DMA

MMIO 是 CPU 读写设备寄存器，DMA 是设备自己读写内存。两者走不同的路径，报错的含义也不同。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 的目标。

## 功能清单

r[kernel-mmio-dma.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 按配置安放设备寄存器窗口 | √ | 每个设备 0x200 字节，不能重叠。只有配置里写了的设备存在。 |
| 内核查有哪些设备 | √ | [启动信息表](kernel-interface-semantics.md#r-ifs.boot-info)按地址从小到大列出每个设备的地址和中断线，空插槽也在内。KMiri 不生成设备树和 ACPI 表。 |
| CPU 用 volatile 读写访问寄存器 | √ | 有页表时先翻译地址，再看物理地址是否落在设备窗口里。 |
| 检查访问的宽度和位置 | √ | 对设备窗口做普通读写、访问设备没有的寄存器都会报错。 |
| 访问既没有内存也没有设备的地址 | √ | volatile 读写报 `machine rule violation (frame)`，普通读写报 UB。 |
| DMA 范围与方向检查 | √ | 设备只能碰内核用 `dma_map` 交出、方向相符、还没收回的内存。 |
| DMA 按普通内存访问检查 | √ | 越界、释放后使用、写只读内存、别名、与 CPU 的数据竞争照常报。 |
| 设备地址转换（IOMMU） | √ | `dma_translation = true` 时设备按内核分配的设备地址访问，查不到登记就被拦下，内存不会被碰到。 |
| DMA 读取未初始化内存 | - | 报不支持，不把读到的值当作任意硬件值继续执行。 |
| 端口读写、PCI | × | 机器里没有这类设备。原生用到它们的驱动在移植层被换到 virtio-mmio。 |
| 任意硬件或通用总线仿真 | × | 只有 [virtio 一族](kernel-virtio.md)。 |

## MMIO 访问流程

r[kernel-mmio-dma.mmio-access]

内核照原样做 volatile 读写，KMiri 在这一步拦下来。翻译后的物理地址落在某个设备窗口里，就交给那个设备。落在窗口之外，按内存访问处理。

驱动用到了没有建模的寄存器或特性时报「不支持」，要和内核的 UB 分开记录。

## DMA 访问流程与检查

r[kernel-mmio-dma.dma-checking]

驱动交出缓冲区时调 `dma_map(daddr, ptr, len, dir)`，收回时调 `dma_unmap(daddr, len)`。`daddr` 是设备用的地址，没有地址转换时就是物理地址。`dir` 按设备的角度写：0 只读，1 只写，2 都可以。两种机器各怎么查、哪些情况报 UB、哪些报用法错，见 [DMA 的语义](kernel-interface-semantics.md#r-ifs.dma)。默认的机器没有地址转换。

设备的每次访问要过两条检查，依据不同：

- 按普通内存访问查，依据是 Rust 规则。违反的是语言级 UB。
- 按登记查，依据是 DMA 的交接规则：设备只能碰内核交出、方向相符、还没收回的内存。违反是内核的错误，但不是 Rust 定义的 UB，报告的标题是 `machine rule violation (dma)`。

设备访问内存时按非原子访问记账，所有设备合起来是数据竞争检查里的一方。交出内存和写设备寄存器让内核先做的事先于设备，收回内存、读设备寄存器和收到任何一次中断让设备做完的事先于内核。内核对已交出的内存做普通读写、中间又没有这些同步时，报数据竞争。对照[有同步的访问][sync]与[未同步的设备读][race]。

设备之间不分开记账，一个设备的中断可能掩盖另一个设备上的竞争。这只会漏报，不会误报。完整规则见[数据竞争](kernel-interface-semantics.md#r-ifs.race)。

## 源代码

r[kernel-mmio-dma.sources]

[设备总线与寄存器访问][bus]、[DMA 的登记、检查与访问][dma]、[volatile 访问入口][volatile]、[报错里注明设备][diagnostics]、[访问没交出的内存][not-handed]、[有地址转换时的同一种错误][translation]

[bus]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/bus.rs
[dma]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/dma.rs
[volatile]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/intrinsics/mod.rs
[diagnostics]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/diagnostics.rs
[sync]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/pass/kmiri/dma-map-synchronized.rs
[race]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/fail/kmiri/dma-map-race-read.rs
[not-handed]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/fail/kmiri/dma-map-write-not-handed-over.rs
[translation]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/tests/fail/kmiri/dma-translation-not-handed-over.rs
