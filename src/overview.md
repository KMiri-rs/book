# 系统总览

## 定位

KMiri 是基于 Miri 的 Rust 内核执行与检查环境：为选定的内核操作提供解释器能够理解的执行语义，并检查相关 Rust 执行中的未定义行为。

## 组件构成

* kmiri：基于 Miri 的解释器扩展，负责内核执行环境与原有检查机制的对接。
* MIR Debugger：交互式调试工具，用于观察 MIR 执行位置、调用栈、内存对象和检查状态，辅助分析执行过程及错误原因。

## 架构概览

![KMiri 构建、分析与报告流程][kmiri-arch]

[kmiri-arch]: images/KMiri-arch.png

构建阶段完成内核源代码适配、工具链适配和构建方式适配，生成供 KMiri 解释执行的 MIR。

分析阶段中，解释器逐步执行内核 MIR，包括内存管理、线程调度等 Rust 逻辑，并在执行过程中进行 Miri 原有检查与 KMiri 扩展检查。遇到底层操作时，通过 Shims 接入非 Rust 操作的模拟或简化实现；配置文件提供环境参数和行为配置。虚线箭头表示将返回结果与执行效果补充到 Rust 执行中。

报告阶段输出分析报告。

## Rust 内核适配路线图

r[overview.kernel.roadmap]

以下为[总仓库 1456ca1][root] 固定的源码和配置。表中列出可以从代码核对的执行路径，测试结果需另附具体运行记录。四个内核共用[内核接口与移植规范](core-design/kernel-interface.md#r-iface.porting)，跑在同一种抽象机器上：没有真实平台的中断控制器、定时器和串口芯片，设备只有 virtio-mmio 一族。

| 内核与目标 | 入口和可观察路径 | 验证边界 |
| --- | --- | --- |
| 星绽（Asterinas，框架内核，编译目标 x86-64） | [OSDK 测试内核][init]创建任务并让出 CPU。[从核启动][ap]和[跨核 TLB 失效用例][shootdown]使用各自的栈和页表上下文。 | 单核初始化、SMP 测试和完整内核运行分别统计。 |
| DragonOS（编译目标 x86-64） | [启动脚本与配置][dragon]从内核入口运行到 init，再由用户程序的步骤文件关机。根文件系统可以是 initramfs 或 VirtIO 块设备，CPU 可以是一个或两个。 | 内核执行自己的系统调用路径，用户程序的机器指令不参与解释。 |
| Tock（编译目标 RV64，微内核） | 两块 KMiri 板：[内核自测板][tock]，和按 Tock 自己的 QEMU CI 配置的[应用测试板][tock-ci]。没有页表。应用的步骤文件通过[架构层][tock-arch]进入内核，每次内存访问按内存保护表检查。 | 没有应用、也没有后续事件时，运行以 `all started CPUs are halted` 结束，这是内核自测板的正常结尾。检验应用路径需要加载对应应用和步骤文件。 |
| BlueOS（编译目标 RV64） | [GN 构建入口][blueos]使用内核自己的分配器和调度器。[机器配置][bos-config]有两个 CPU、没有设备，[架构层][bootstrap]启动从核并接入上下文切换。 | 逐项核对选中的内核测试、实际执行的核和终止原因。 |

Rust for Linux 的[单测与 doctest](appendix/rust-for-linux.md)需要单独说明外部 C 代码的处理方式。Redox 的 [RMM 示例][redox]使用 `EmulateArch`。这两类模块路径不能证明整个内核已经在 KMiri 下启动。

### 构建入口

见[运行与调试](running-and-debugging.md)。OSDK 负责构建星绽的测试内核，其他内核使用自己的构建入口。各入口最终需要将目标架构的 MIR、机器配置和运行参数交给同一版本的 KMiri。

[root]: https://github.com/TongmingLAIC/KMiri-rs/tree/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5
[init]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/tests/init/src/lib.rs
[ap]: https://github.com/KMiri-rs/asterinas/blob/c2e2b56ba17db6fe605ddf1affa2f9cae13c279c/ostd/src/arch/miri/boot/smp.rs
[shootdown]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/tests/smp-tlb-shootdown/src/lib.rs
[dragon]: https://github.com/KMiri-rs/DragonOS/blob/f5ea217bf374df35f78e890994e8f85366deabef/tools/kmiri/README.md
[tock]: https://github.com/KMiri-rs/tock/blob/6e85cabbe3ce5173df42c52d46c234a079fccc3c/boards/configurations/kmiri/kmiri-test-kernel/README.md
[blueos]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/blueos/README.md
[bos-config]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/blueos/kmiri.toml
[bootstrap]: https://github.com/KMiri-rs/vivoblueos-kernel/blob/10a3355f1cb95420062996fab0cd151eab557e89/kernel/kernel/src/arch/kmiri/mod.rs
[redox]: https://github.com/KMiri-rs/Redox/blob/f01a561d85a2e02e90e997f81241cce938c56354/rmm/src/main.rs
[tock-ci]: https://github.com/KMiri-rs/tock/blob/6e85cabbe3ce5173df42c52d46c234a079fccc3c/boards/configurations/kmiri/kmiri-test-ci/README.md
[tock-arch]: https://github.com/KMiri-rs/tock/blob/6e85cabbe3ce5173df42c52d46c234a079fccc3c/arch/kmiri/README.md
