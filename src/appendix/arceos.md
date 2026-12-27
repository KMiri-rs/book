# ArceOS 的 KMiri 适配

运行 `make arceos` 看到 `Primary CPU 0 init OK.`，能说明什么？这行日志来自 ArceOS 的 [`rust_main`][bootstrap]。主核已经完成当前配置的初始化，执行过构造函数，接下来才会调用应用。要验证调度器能把睡眠的线程唤醒，还得继续看到工作线程恢复、主线程成功等待它退出，最后由内核关机。

本文记录 TGOSKits 基于 [`ee5a7dfc9`][base] 的一次单核适配。该提交用于对照原始代码。复现 KMiri 路径还需要 TGOSKits 中的 `os/arceos/kmiri/` 及配套的内核改动，使用 Make 命令时还需要 `kmiri/Makefile` 中的 `arceos` 目标。下文的代码路径以 `tgoskits/` 为根。

## 从组件检查走到内核入口

最初单独验证分配器和任务组件。这能检查分配和释放，却回答不了两个问题。内核自己的初始化顺序能否在 KMiri 下走通？启动线程让出 CPU 后，调度器能否再切回这条线程？

为此，在 `os/arceos/kmiri/` 建立独立的 Cargo 工作区。板级代码负责把 KMiri 的启动信息转换成 ArceOS 所需的平台接口。主核从原有的 `modules/axruntime/src/bootstrap.rs` 进入运行时，保留其中的初始化顺序和退出路径。

```text
miri_start                         读取 KMiri 启动表
  arch::boot                       安装 CPU 0 本地数据，注册中断入口
  arch::enter_runtime              建立可恢复的启动上下文
    ax_runtime::rust_main(0, 0)    主核编号为 0，无设备树
      ax_ctor_bare::call_ctors     在各子系统初始化后调用构造函数
      ax_app_entry                 调用板级测试应用的 C ABI main
      terminate                    应用返回后排空输出并关机
```

ArceOS 将应用和内核一起构建。这里选择了一个 `no_std` 测试应用，直接依赖 `ax-runtime`。运行时执行堆初始化、调度器和定时器服务启动、驱动探测等步骤。板上没有串口设备，探测返回 `NoSerialDevice` 时继续使用 HAL 控制台。

### 给启动线程一块能切回的栈

KMiri 的解释器入口不能直接充当调度器恢复的目标。若从入口直接调用 `rust_main`，即使能打印启动日志，主线程等待工作线程时仍需要一个可恢复的上下文。

`components/axcpu/src/context/kmiri.rs` 中的 `TaskContext::boot` 先用 `kern_miri_context_create` 创建上下文，保存它的编号，再切入其中执行 `rust_main`。调度器建立初始任务时取回同一个编号。后续任务使用运行时分配的栈，创建上下文时传入实际栈顶和大小。切换时只传递编号，避免将上下文的可变借用保留到另一个任务执行期间。

[机器描述](../core-design/kernel-interface-semantics.md)中的内存划分如下。板级实现采用恒等映射，关闭页表模拟。

| 区域 | 起始地址 | 大小 | 用途 |
| --- | --- | --- | --- |
| `Ram` | `0x02000000` | 32 MiB | 交给 ArceOS 的 buddy-slab 分配器 |
| `CpuArea` | `0x05000000` | 1 MiB | CPU 0 本地数据 |
| `BootStack` | `0x05100000` | 4 MiB | 启动上下文，栈顶为 `0x05500000` |

### 保留注册表和中断分发

原生启动依靠链接器提供若干段的边界。KMiri 按同尺寸的记录收集链接段，而每 CPU 变量的大小和对齐各不相同。适配层从 `.percpu.init` 的注册记录重建偏移，结合 `.percpu.align` 和 64 字节模板对齐运行原有布局检查及初始化函数。`.driver.register` 和 `.init_array` 分别交给驱动探测和构造函数遍历。测试应用注册了一个构造函数，重复调用会立即触发断言，漏调则在进入应用时触发断言。

板级时钟读取 KMiri 虚拟时间，按截止时间设置一次性定时器。到期时，注册的入口递增中断计数，再经 `ax_cpu::trap::dispatch_irq` 分发给内核。工作线程在睡眠 2 毫秒前后同时检查时间差和中断计数。这两个条件分别检查提前返回和等待期间没有发生定时器中断的情况。

### 让解释器看见堆对象的生死

一整块 `Ram` 在内核运行期间始终存在，slab 中的单个对象却可以反复分配、释放。只登记内存池，解释器就缺少判断对象何时失效的信息。

在 `memory/ax-alloc/src/buddy_slab.rs` 的两处交接点，分配器把指针、大小和对齐传给[对象生命周期原语](../core-design/kernel-allocation.md)。分配时将 `kern_miri_object_born` 返回的指针交给调用者，释放时将 `kern_miri_object_died` 返回的底层指针交还分配器。这样即使 slab 仍然存在，旧对象的指针也已经失效。

正例分配并释放 128 字节的向量，核对堆用量，再将另一个向量扩到 16 KiB，检查跨页扩容后原数据仍在。反例保留第一次分配的指针，在 `drop(data)` 后执行 `read_volatile(stale)`，直接检验对象边界是否生效。

## 启动过程中修正的共享代码

进入真实调度路径后，一些指针需要跨越队列操作或任务切换继续使用。适配时将下列修正放回共享实现，保留 KMiri 的借用检查。改动位置和理由逐项登记在 `os/arceos/kmiri/port-audit.toml`。

| 位置 | 需要保留的约束 | 做法 |
| --- | --- | --- |
| `components/ax-task` | 队列键必须在节点重新入队后仍可使用 | 由链接持有节点分配，避免从短期借用派生长期指针。调度记录移入最终位置后再取得策略指针 |
| `modules/axruntime/src/thread/context.rs` | 从任务头恢复外层对象时需要覆盖整个对象的访问权限 | 使用原始头指针，避免从字段引用向外扩展 |
| `memory/buddy-slab-allocator` | 链表维护可能使先前取得的头部借用失效 | 在持锁状态下，修改链表后重新取得 slab 头 |
| `components/axcpu` 与 `components/ctor_bare` | 间接调用要保留函数指针出处并匹配调用约定 | IRQ 回调用原子指针保存，构造函数按注册宏生成的 C ABI 调用 |

## 复现单核启动

在聚合仓库根目录执行。板级脚本用 `nightly-2026-11-16` 构建 KMiri 和 cargo-miri，需要 rustc-dev、rust-src、llvm-tools-preview 及 `riscv64imac-unknown-none-elf` 目标。该目标提供数据布局，原生固件、someboot 和切栈汇编不在解释执行范围内。

```bash
make -C kmiri arceos
```

正常运行以 0 退出。去除时间戳和任务编号后，日志应依次包含以下内容。

```text
Primary CPU 0 init OK.
ArceOS KMiri: application entered
ArceOS KMiri: worker running
ArceOS KMiri: worker woke
ArceOS KMiri: application passed
```

最后一行在主线程成功 `join` 后打印。板级关机接口还会检查应用是否设置了通过标志，防止启动中途因 panic 关机也被判为成功。

| 单项命令（在 `kmiri/` 下） | 本次观察 |
| --- | --- |
| `make arceos ARCEOS_MODE=check` | 类型检查通过，不启动内核 |
| `make arceos ARCEOS_MODE=stacked` | Stacked Borrows 下按序输出并正常关机 |
| `make arceos ARCEOS_MODE=tree` | Tree Borrows 下按序输出并正常关机 |
| `make arceos ARCEOS_MODE=uaf` | KMiri 在旧指针读取处报告对象已释放，诊断指向先前的 `drop(data)` |

反例中被测程序应退出 1，检查脚本确认退出码、应用入口和诊断位置后才返回 0。两种借用模型的正例都固定种子为 0，使用 permissive provenance 允许内核的整数地址转换。结果只覆盖这次执行，未验证严格出处模式、SMP、分页、TLS、外设 DMA 或文件系统和网络。

## 怎样运行 ArceOS 自带的内核测试

上面的 `application passed` 来自 KMiri 板级应用。[TGOSKits 的 Rust 测试套件][suite] 有自己的入口和判定条件。以 [`task-sleep`][sleep] 为例，宿主机上的 `xtask` 选择用例、构建镜像、启动 QEMU 并检查输出。**测试函数在启动后的 ArceOS 内执行**。它既检查内核接口 `ax_sleep_until` 对已到期和越界截止时间的处理，也检查 `std::thread::sleep` 是否提前返回。

从 `tgoskits/` 根目录执行以下命令。使用仓库指定的 Rust 工具链，实际运行还需要目标架构的 QEMU。Linux 上编译 `xtask` 时若找不到 `libudev.pc`，请检查 pkg-config 和 libudev 开发包。

```bash
# 列出该架构可用的 Rust 用例
cargo xtask arceos test qemu --arch riscv64 --test-group rust --list

# 查看单项执行计划，不构建内核镜像，不启动 QEMU
cargo xtask arceos test qemu --arch riscv64 --test-group rust --test-case task-sleep --plan

# 构建并启动内核，执行这一项
cargo xtask arceos test qemu --arch riscv64 --test-group rust --test-case task-sleep
```

本次在上述基点的工作树中运行了第二条命令。计划显示 1 个用例、1 次启动、4 个虚拟 CPU，入口为 `crate::task::sleep::run`。这是 QEMU 的执行计划，未实际启动 QEMU。

测试 ID 和批次见 [`suite.toml`][manifest]。构建脚本生成测试函数表，目标机上的 [runner][runner] 执行用例并汇总结果。检查 `ArceOS test suite run OK!` 和外层命令退出码。批次可以共用一次启动，因此不能假定每个函数都重新初始化了堆。

把这套测试搬到 KMiri 上还差一段启动路径。原套件通过 `ax-std` 接入工具链的 Rust 标准库，运行时经 `__axstd_std_check_entry` 进入标准启动流程。当前板级应用走的是 [`ax_app_entry`][runtime] 的 C ABI `main` 分支。后续接入时需要确认标准库分配、线程和时钟请求经相应的 libc 与 POSIX 适配层到达 ArceOS。宿主机的 `cargo test` 可以单独验证组件逻辑，无法证明这条内核调用链已经运行。

[base]: https://github.com/KMiri-rs/tgoskits/tree/ee5a7dfc9bb263ef607f72b1d8af8935912a5720
[bootstrap]: https://github.com/KMiri-rs/tgoskits/blob/ee5a7dfc9bb263ef607f72b1d8af8935912a5720/os/arceos/modules/axruntime/src/bootstrap.rs#L81-L298
[runtime]: https://github.com/KMiri-rs/tgoskits/blob/ee5a7dfc9bb263ef607f72b1d8af8935912a5720/os/arceos/modules/axruntime/src/lib.rs#L148-L165
[suite]: https://github.com/KMiri-rs/tgoskits/blob/ee5a7dfc9bb263ef607f72b1d8af8935912a5720/test-suit/arceos/rust/README.md
[manifest]: https://github.com/KMiri-rs/tgoskits/blob/ee5a7dfc9bb263ef607f72b1d8af8935912a5720/test-suit/arceos/rust/suite.toml
[runner]: https://github.com/KMiri-rs/tgoskits/blob/ee5a7dfc9bb263ef607f72b1d8af8935912a5720/test-suit/arceos/rust/src/runner.rs
[sleep]: https://github.com/KMiri-rs/tgoskits/blob/ee5a7dfc9bb263ef607f72b1d8af8935912a5720/test-suit/arceos/rust/src/task/sleep.rs
