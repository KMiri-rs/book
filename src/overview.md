# 系统总览

## 定位

KMiri 是基于 Miri 的 Rust 内核执行与检查环境：为选定的内核操作提供解释器能够理解的执行语义，并检查相关 Rust 执行中的未定义行为。

## 组件构成

* kmiri：基于 Miri 的解释器扩展，负责内核执行环境与原有检查机制的对接。
* MIR Debugger：交互式调试工具，用于观察 MIR 执行位置、调用栈、内存对象和检查状态，辅助分析执行过程及错误原因。

## 架构概览

![KMiri 构建、分析与报告流程][kmiri-arch]

图中的「Shims」包括 Miri 原有的 shim 和 KMiri 的原语。

[kmiri-arch]: images/KMiri-arch.png

构建阶段完成内核源代码适配、工具链适配和构建方式适配，生成供 KMiri 解释执行的 MIR。

分析阶段中，解释器逐步执行内核 MIR，包括内存管理、线程调度等 Rust 逻辑，并在执行过程中进行 Miri 原有检查与 KMiri 扩展检查。内核原来用汇编完成的操作，改为调用 KMiri 的[原语](core-design/kernel-interface.md)；配置文件提供环境参数和行为配置。虚线箭头表示将返回结果与执行效果补充到 Rust 执行中。

报告阶段输出分析报告。

### 分层
r[overview.layers]

从上往下看，一次运行由四部分组成：

1. **执行的代码**，也就是内核的 MIR。它原样解释执行，其中有两种调用由解释器直接完成：
   - Miri 原有的 shim：解释器代为实现的外部函数，例如 `memcpy`；
   - KMiri 的原语：由内核的移植层发出。移植层以外的代码不直接调原语，只经过移植层实现的函数：内核原有的架构接口，和内核自己的[钩子](core-design/kernel-interface.md#r-iface.porting.hooks)（主要在分配器和 DMA 的边界）。少数地方在 KMiri 下换了实现，见[不是钩子的改动](core-design/kernel-interface.md#r-iface.porting.other)。

   内核和 KMiri 之间的完整接口还包括机器描述、启动信息表和访问拦截，见[四个面](core-design/kernel-interface.md#r-iface.faces)。
2. **扩展后的抽象机**。Miri 原来的机器有内存分配、指针来源、初始化状态、别名状态和线程。KMiri 在它外面加了物理内存、页表和快表、多个 CPU、中断和时间、内核自己切换的执行流。两者是同一台机器：一次访问先由新加的部分找到落在哪块内存，再由原来的部分判断合不合规则。
3. **设备**，在机器的侧边。virtio-mmio 设备通过寄存器、中断线和 DMA 与机器来往，不是机器状态的一部分。
4. **UB 检查**，在最下面。原有的检查（初始化、边界、别名、数据竞争等）照旧；新加的是机器规则的检查（页帧、地址翻译和 DMA），以及分配器重复归还、切到已经不在的执行流这类检查。

## Rust 内核适配路线图

r[overview.kernel.roadmap]

以下为[总仓库 1456ca1][root] 固定的源码和配置。表中列出可以从代码核对的执行路径，测试结果需另附具体运行记录。四个内核共用[内核接口与移植规范](core-design/kernel-interface.md#r-iface.porting)，跑在同一种抽象机器上：没有真实平台的中断控制器、定时器和串口芯片，设备只有 virtio-mmio 一族。

| 内核与目标 | 入口和可观察路径 | 验证边界 |
| --- | --- | --- |
| 星绽（Asterinas，框架内核，编译目标 x86-64） | [OSDK 测试内核][init]创建任务并让出 CPU。[从核启动][ap]和[跨核 TLB 失效用例][shootdown]使用各自的栈和页表上下文。 | 单核初始化、SMP 测试和完整内核运行分别统计。 |
| DragonOS（编译目标 x86-64） | [启动脚本与配置][dragon]从内核入口运行到 init，再由[用户程序](core-design/kernel-interface-semantics.md#r-ifs.user)关机。根文件系统可以是 initramfs 或 VirtIO 块设备，CPU 可以是一个或两个。 | 内核执行自己的系统调用路径，用户程序的机器指令不参与解释。 |
| Tock（编译目标 RV64，微内核） | 两块 KMiri 板：[内核自测板][tock]，和按 Tock 自己的 QEMU CI 配置的[应用测试板][tock-ci]。没有页表。应用在这个版本里写成步骤文件（之后的版本也可以写成 [Rust 函数](core-design/kernel-interface-semantics.md#r-ifs.user.rust)），通过[架构层][tock-arch]进入内核，每次内存访问按内存保护表检查。 | 没有应用、也没有后续事件时，运行以 `all started CPUs are halted` 结束，这是内核自测板的正常结尾。检验应用路径需要加载对应的应用和它的步骤文件。 |
| BlueOS（编译目标 RV64） | [GN 构建入口][blueos]使用内核自己的分配器和调度器。[机器配置][bos-config]有两个 CPU、没有设备，[架构层][bootstrap]启动从核并接入上下文切换。 | 逐项核对选中的内核测试、实际执行的核和终止原因。 |

Rust for Linux 的[单测与 doctest](appendix/rust-for-linux.md)需要单独说明外部 C 代码的处理方式。Redox 的 [RMM 示例][redox]使用 `EmulateArch`。这两类模块路径不能证明整个内核已经在 KMiri 下启动。

### 构建入口

见[运行与调试](running-and-debugging.md)。OSDK 负责构建星绽的测试内核，其他内核使用自己的构建入口。各入口最终需要将目标架构的 MIR、机器配置和运行参数交给同一版本的 KMiri。

[root]: https://github.com/TongmingLAIC/KMiri-rs/tree/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5
[init]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/tests/init/src/lib.rs
[ap]: https://github.com/KMiri-rs/asterinas/blob/82cb9e795c6ebeb435c77d410a6896067de7afe4/ostd/src/arch/miri/boot/smp.rs
[shootdown]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/tests/smp-tlb-shootdown/src/lib.rs
[dragon]: https://github.com/KMiri-rs/DragonOS/blob/c8a99a8672de257f62671ee0f855b8ff2e4faeed/tools/kmiri/README.md
[tock]: https://github.com/KMiri-rs/tock/blob/a90f0ff04f4e991c08ce1ff6c2061712cb2c5066/boards/configurations/kmiri/kmiri-test-kernel/README.md
[blueos]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/blueos/README.md
[bos-config]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/blueos/kmiri.toml
[bootstrap]: https://github.com/KMiri-rs/vivoblueos-kernel/blob/10a3355f1cb95420062996fab0cd151eab557e89/kernel/kernel/src/arch/kmiri/mod.rs
[redox]: https://github.com/KMiri-rs/Redox/blob/f01a561d85a2e02e90e997f81241cce938c56354/rmm/src/main.rs
[tock-ci]: https://github.com/KMiri-rs/tock/blob/a90f0ff04f4e991c08ce1ff6c2061712cb2c5066/boards/configurations/kmiri/kmiri-test-ci/README.md
[tock-arch]: https://github.com/KMiri-rs/tock/blob/a90f0ff04f4e991c08ce1ff6c2061712cb2c5066/arch/kmiri/README.md
