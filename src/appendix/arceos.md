# ArceOS 的 KMiri 适配

**KMiri 已能在单核 ArceOS 上运行 7 个 Rust 内核用例。** 主核执行原有的 [`rust_main`][bootstrap]，初始化内核堆、调度器和中断，再进入测试应用。看到 `Primary CPU 0 init OK.` 时，应用还没有开始执行。判断用例是否通过，要看每项结果、套件结束标志和退出码。

本文按 [TGOSKits 适配版本 `988be0af8`][port] 记录，原始代码基点为 [`ee5a7dfc9`][base]。改动见 [TGOSKits PR #1][pr]。下文源码路径以 `tgoskits/` 为根，命令默认在 KMiri 聚合仓库根目录执行。

## ArceOS 原生平台与 KMiri 适配对照

ArceOS 将应用和内核一起构建。原生平台一列描述 TGOSKits 可按目标和功能选择的能力，具体镜像只包含所选配置。KMiri 一列描述本次实际接入的单核板。

| 内核模块或启动阶段 | ArceOS 原生平台 | KMiri 当前实现 | 适配状态 |
| --- | --- | --- | --- |
| 固件与早期引导 | 固件、someboot 和架构启动代码交接启动信息 | `miri_start` 读取 KMiri 启动表，直接建立启动上下文 | 跳过原生引导 |
| 主核入口 | [`ax_runtime::rust_main`][bootstrap] | 在可恢复的启动栈上调用同一函数，参数为 `(0, 0)` | 复用原实现 |
| 物理内存 | 平台提供可用内存区域 | 32 MiB 固定内存池，另留 CPU 本地数据区和启动栈 | 固定配置 |
| 堆分配器 | `ax-alloc` 使用 buddy-slab | 同一分配器，分配和释放时向解释器登记对象生命周期 | 已接入 |
| 每 CPU 数据 | 按原生链接布局初始化 | 由注册记录重建偏移，复用布局检查和初始化函数 | 已接入单核 |
| 任务调度 | `ax-task` 选择下一个任务 | 同一调度器负责运行队列、抢占、阻塞和唤醒 | 复用原实现 |
| 线程创建与回收 | 运行时分配栈并管理线程生命周期 | 使用运行时分配的栈，执行创建、睡眠、唤醒和 `join` | 已接入 |
| 上下文切换 | 架构汇编保存和恢复寄存器、切栈 | 用 KMiri 上下文原语保存和恢复执行位置 | 替换底层切换 |
| 时钟与中断 | 硬件计数器、定时器和中断控制器 | 虚拟时钟触发定时中断，进入原有 IRQ 分发和内核定时器服务 | 已接入定时中断 |
| 驱动与控制台 | 按平台探测设备并选择串口 | 执行 rdrive 静态探测，无串口时使用 HAL 控制台 | 部分接入 |
| 构造函数 | 遍历链接器生成的 `.init_array` | KMiri 收集注册项，由原有遍历函数按 C ABI 调用 | 已接入 |
| 应用与内核测试 | 可选择 `apps/arceos/` 应用或原生测试镜像 | 板级 `main` 运行启动回归，或调用原套件执行器 | 已验证 7 项 |
| Rust 标准库与 POSIX | Rust 测试经工具链 `std`、libc 和 POSIX 适配层 | 裸机测试直接使用 `ax_std` 和 `alloc` | 未覆盖标准库兼容路径 |
| 退出与关机 | `terminate` 排空输出并请求平台关机 | 同一退出流程，板级关机接口向解释器返回结果 | 已接入 |
| 分页与地址空间 | 可启用页表管理 | 恒等映射，`page_table = false` | 未启用分页 |
| SMP 与核间中断 | 可启动多个 CPU、投递 IPI | 仅 CPU 0，无从核启动和跨核调度 | 未接入 |
| 内核 TLS | 可启用线程局部存储 | 当前要求 TLS 指针为零 | 未启用 |
| VirtIO 与 DMA | 按平台选择设备及驱动 | 此板没有挂载 MMIO 设备 | 未接入 |
| 文件系统与网络 | 可按应用启用 | 当前配置未启用相关功能 | 未验证 |

表中“已接入”表示该路径能在本次配置下执行。例如，定时器用例能验证内核回调的触发顺序和取消行为，无法据此判断真实中断控制器的寄存器操作是否正确。

## 已验证的内核用例

下表按实际运行日志列出两种借用模型的结果。“未测”表示本次没有用该模型运行这项测试。

| [用例 ID][manifest] | 在单核上检查的行为 | Stacked Borrows | Tree Borrows |
| --- | --- | --- | --- |
| `cpu-capacity` | 对照 HAL 和调度器的 CPU 数量，在线程中核对容量与非法编号 | 通过 | 通过 |
| `memtest` | ArceOS 的 `memcpy`、对齐分配和分配失败后的恢复 | 通过 | 未测 |
| `task-affinity` | 8 个线程绑定 CPU 0，反复让出 CPU 后核对运行位置 | 通过 | 未测 |
| `task-executor` | 嵌套轮询、延迟唤醒、超时取消和线程间唤醒 | 通过 | 未测 |
| `task-kernel-timer` | 软硬定时器的回调顺序、重启、取消和延迟回收 | 通过 | 通过 |
| `task-preempt-guard` | 嵌套抢占保护下，实时任务何时能获得 CPU | 通过 | 通过 |
| [`task-sleep`][sleep] | 过期与溢出的截止时间、正常睡眠和提前唤醒检查 | 通过 | 通过 |

**单核通过的边界。** `memtest` 明确报告跳过并行分配和跨核释放，`task-affinity` 也不会进入跨核迁移分支。当前板级入口只开放表中 7 项，未接入完整 `general` 批次、C 测试组或外设测试组。

### 还有哪些测试可以接入

在 TGOSKits `78631bc28` 上核对 [Rust 套件清单][manifest] 和
`make -C kmiri arceos TEST=list`，清单的 14 个批次共有 **42 个不同的测试 ID**，
其中 `general` 有 28 个。KMiri 入口开放的 7 个 ID 都来自 `general`，通过记录见上表。
余下 35 个未开放，包含其他架构或专用设备的测试，不能计为运行失败。
上述统计只覆盖 `test-suit/arceos/rust/suite.toml`，不含 C 套件、板卡测试和各组件的白盒测试。

建议按依赖扩展，以下均为候选，尚未在 KMiri 验证。

| 优先方向 | 代表用例 | 接入条件与验收重点 |
| --- | --- | --- |
| 单核调度与中断 | `task-priority`、`task-irq` | 对照 `rust/src/task/` 下的测试实现，将裸机配置需要的线程、计时和容器接口接到 `ax_std`、`core`、`alloc`。保留同核优先级与完成顺序、首次切入和唤醒后 IRQ 状态的原始断言。 |
| 等待与同步 | `task-wait-queue`、`task-mutex` | 前者依赖 TLS 和故障注入，后者依赖 libc。先确认被测接口能原样保留，再接入等待、竞争和唤醒场景。 |
| 多核 | `task-ipi`、`task-rt-policy` | 补齐次核启动、每核上下文、IPI 和分配器并发路径。`task-rt-policy` 至少需要三个 CPU。只增加配置中的 CPU 数不足以验证跨核执行。 |
| 内存与设备 | `task-stack-guard-page`、`virtio-block-lifecycle` | 前者需要可触发保护页异常的虚拟栈，后者需要块设备探测、队列、中断和 DMA 所有权通知。分别核对故障位置或请求完成与回收。 |

新增用例时先核对 `suite.toml` 的入口与 Cargo 特性，再同步
`os/arceos/kmiri/Cargo.toml` 的特性转发和 `suite.sh` 的允许列表。
列表出现新 ID 只说明可以选择，执行证据按下一节核对。
[StarryOS](starryos.md) 复用了这块板，并增加了进程和用户地址空间处理。
这些能力不会自动启用 ArceOS 测试应用的分页、TLS 或多核配置。

### 在 KMiri 中选择用例

使用聚合仓库的 `rust-toolchain.toml`，本次为 `nightly-2026-11-16`。需要 rustc-dev、rust-src、llvm-tools-preview、`riscv64imac-unknown-none-elf` 目标，以及 bindgen 能找到的 libclang。板级脚本默认从相邻的 `kmiri/` 构建解释器与 cargo-miri。

以下命令直接调用 [板级脚本][board]，无需依赖 Makefile 中是否已有 `arceos` 目标。

```bash
board=tgoskits/os/arceos/kmiri
"$board/suite.sh" list
"$board/suite.sh" task-sleep
"$board/suite.sh" task-affinity,task-executor,task-sleep
ARCEOS_MODE=tree "$board/suite.sh" task-kernel-timer,task-preempt-guard
```

若 `kmiri/Makefile` 已支持 `TEST`，也可用 `make -C kmiri arceos TEST=list` 和 `make -C kmiri arceos TEST=task-sleep`。多个 ID 用逗号分隔，共用一次内核启动，执行顺序由 [`suite.toml`][manifest] 决定。设置 `ARCEOS_MODE=check` 只做类型检查。

以单独运行 `task-sleep` 为例，以下为一次运行中的关键输出。耗时按虚拟时钟计算。

```text
Primary CPU 0 init OK.
ArceOS KMiri: application entered
ArceOS test suite run begin: 1 tests
ARCEOS_TEST_BEGIN feature=task-sleep name=bounded task sleeps
ARCEOS_TEST_END feature=task-sleep name=bounded task sleeps status=pass elapsed_ms=110
ArceOS test suite run OK!
ArceOS KMiri: application passed
```

[板级应用][app] 在构造函数检查通过后调用 `arceos_test_suit::run()`。原生应用与 KMiri 共用生成的用例表和 [runner][runner]，由它逐项调用测试函数，并在任务测试后恢复执行线程的亲和性和调度策略。脚本还要求运行数量与请求一致、每个 ID 都有通过记录、套件和应用都报告成功、命令以 0 退出。

### 两条路径各验证了什么

以 `task-sleep` 为例，两种配置都会调用 `ax_sleep_until`，检查过期、溢出和正常截止时间。随后同一份测试函数再请求睡眠 100 毫秒，允许最多提前 5 毫秒返回。这里的线程和时间接口取决于[测试库的编译配置][lib]。

| 配置 | 应用入口 | 相对睡眠经过的接口 |
| --- | --- | --- |
| KMiri 裸机 | [`ax_app_entry`][runtime] 调用 C ABI 的 `main` | `ax_std::thread::sleep` 直接进入 ArceOS 的任务接口 |
| 原生 Rust 套件 | `__axstd_std_check_entry` 进入标准库启动流程 | 工具链的 `std::thread::sleep` 经 libc 和 POSIX 适配层进入 ArceOS |

两条路径的测试函数都在启动后的内核中执行。KMiri 使用 `alloc` 访问内核全局分配器，并与原生配置共用 ArceOS 的 `memcpy` 实现。上述通过记录不涵盖 musl 启动、pthread 或标准库兼容性。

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
        smoke_test 或套件 runner   根据构建时选择的用例执行其中一条路径
      terminate                    应用返回后排空输出并关机
```

ArceOS 将应用和内核一起构建。板级应用使用 `no_std`，直接依赖 `ax-runtime`。运行时执行堆初始化、调度器和定时器服务启动、驱动探测等步骤。板上没有串口设备，探测返回 `NoSerialDevice` 时继续使用 HAL 控制台。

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

板级时钟读取 KMiri 虚拟时间，按截止时间设置一次性定时器。到期时，注册的入口递增中断计数，再经 `ax_cpu::trap::dispatch_irq` 分发给内核。默认启动回归的工作线程在睡眠 2 毫秒前后同时检查时间差和中断计数。这两个条件分别检查提前返回和等待期间没有发生定时器中断的情况。

### 让解释器看见堆对象的生死

一整块 `Ram` 在内核运行期间始终存在，slab 中的单个对象却可以反复分配、释放。只登记内存池，解释器就缺少判断对象何时失效的信息。

在 `memory/ax-alloc/src/buddy_slab.rs` 的两处交接点，分配器把指针、大小和对齐传给[对象生命周期原语](../core-design/kernel-allocation.md)。分配时将 `kern_miri_object_born` 返回的指针交给调用者，释放时将 `kern_miri_object_died` 返回的底层指针交还分配器。这样即使 slab 仍然存在，旧对象的指针也已经失效。

正例分配并释放 128 字节的向量，核对堆用量，再将另一个向量扩到 16 KiB，检查跨页扩容后原数据仍在。反例保留第一次分配的指针，在 `drop(data)` 后执行 `read_volatile(stale)`，直接检验对象边界是否生效。

## 启动和测试暴露的内核问题

进入真实调度路径后，一些指针需要跨越队列操作或任务切换继续使用。适配时将下列修正放回共享实现，保留 KMiri 的借用检查。改动位置和理由逐项登记在 [`port-audit.toml`][audit]。

| 位置 | 需要保留的约束 | 做法 |
| --- | --- | --- |
| `components/ax-task` | 队列键必须在节点重新入队后仍可使用 | 由链接持有节点分配，避免从短期借用派生长期指针。调度记录移入最终位置后再取得策略指针 |
| `os/arceos/modules/axruntime/src/thread/context.rs` | 从任务头恢复外层对象时需要覆盖整个对象的访问权限 | 使用原始头指针，避免从字段引用向外扩展 |
| `memory/buddy-slab-allocator` | 链表维护可能使先前取得的头部借用失效 | 在持锁状态下，修改链表后重新取得 slab 头 |
| `components/axcpu` 与 `components/ctor_bare` | 间接调用要保留函数指针出处并匹配调用约定 | IRQ 回调用原子指针保存，构造函数按注册宏生成的 C ABI 调用 |

### 为什么线程亲和性测试会发现分配器问题

`task-affinity` 创建并回收多个线程。回收线程对象时，Stacked Borrows 报告读取了未初始化的内存，位置在 `SlabPageHeader::base_from_obj_addr` 对 `hdr.magic` 的读取。原实现从对象所在页向前查找页头。一个 slab 可以跨多页，只有首页存放页头，后续页的起始位置可能已经属于另一个对象。

buddy 分配器申请这块内存时已要求按整个 slab 的大小对齐。修复后在登记时检查对齐，已知布局的释放路径直接用 `addr & !(slab_bytes - 1)` 计算首地址，避免读取其他对象的内容。原用例随后通过。无布局信息的跨核释放路径仍需单独验证。

[修复提交][slab] 保留了完整诊断。由于逐行打印 32 MiB 内存池会生成约 249 MB 文本，提交正文附有无损压缩的原始输出、还原命令和 SHA-256 校验值。

## 单独验证启动和内存反例

不选择套件时，板级应用运行 `smoke_test`。它检查堆分配与扩容，创建工作线程并等待它从定时睡眠中恢复。原生固件、someboot 和切栈汇编不在解释执行范围内。

```bash
cd tgoskits/os/arceos/kmiri
./run.sh
```

若已接入 Makefile，也可在聚合仓库根目录执行 `make -C kmiri arceos`。

正常运行以 0 退出。去除时间戳和任务编号后，日志应依次包含以下内容。

```text
Primary CPU 0 init OK.
ArceOS KMiri: application entered
ArceOS KMiri: worker running
ArceOS KMiri: worker woke
ArceOS KMiri: application passed
```

最后一行在主线程成功 `join` 后打印。板级关机接口还会检查应用是否设置了通过标志，防止启动中途因 panic 关机也被判为成功。

| 单项命令（在 `tgoskits/os/arceos/kmiri/` 下） | 本次观察 |
| --- | --- |
| `./run.sh check` | 类型检查通过，不启动内核 |
| `./test-boot.sh stacked` | Stacked Borrows 下按序输出并正常关机 |
| `./test-boot.sh tree` | Tree Borrows 下按序输出并正常关机 |
| `./test-boot.sh uaf` | KMiri 在旧指针读取处报告对象已释放，诊断指向先前的 `drop(data)` |

反例中被测程序应退出 1，检查脚本确认退出码、应用入口和诊断位置后才返回 0。两种借用模型的正例都固定种子为 0，使用 permissive provenance 允许内核的整数地址转换。结果只覆盖这次执行，未验证严格出处模式、SMP、分页、TLS、外设 DMA 或文件系统和网络。

## 用 QEMU 对照原生标准库路径

需要检查标准库到内核的调用链时，使用 [TGOSKits 原生测试套件][suite]。宿主机上的 `xtask` 负责选择用例、构建镜像、启动 QEMU 和检查输出。

从 `tgoskits/` 根目录执行以下命令。适配分支继承上层 Rust 工具链，实际运行还需要目标架构的 QEMU。Linux 上编译 `xtask` 时若找不到 `libudev.pc`，请检查 pkg-config 和 libudev 开发包。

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

[base]: https://github.com/KMiri-rs/tgoskits/tree/ee5a7dfc9bb263ef607f72b1d8af8935912a5720
[bootstrap]: https://github.com/KMiri-rs/tgoskits/blob/988be0af806a1f1d95bb1e9ed28bae552ad15f1f/os/arceos/modules/axruntime/src/bootstrap.rs#L81-L298
[runtime]: https://github.com/KMiri-rs/tgoskits/blob/988be0af806a1f1d95bb1e9ed28bae552ad15f1f/os/arceos/modules/axruntime/src/lib.rs#L148-L165
[suite]: https://github.com/KMiri-rs/tgoskits/blob/988be0af806a1f1d95bb1e9ed28bae552ad15f1f/test-suit/arceos/rust/README.md
[manifest]: https://github.com/KMiri-rs/tgoskits/blob/988be0af806a1f1d95bb1e9ed28bae552ad15f1f/test-suit/arceos/rust/suite.toml
[runner]: https://github.com/KMiri-rs/tgoskits/blob/988be0af806a1f1d95bb1e9ed28bae552ad15f1f/test-suit/arceos/rust/src/runner.rs
[sleep]: https://github.com/KMiri-rs/tgoskits/blob/988be0af806a1f1d95bb1e9ed28bae552ad15f1f/test-suit/arceos/rust/src/task/sleep.rs
[port]: https://github.com/KMiri-rs/tgoskits/tree/988be0af806a1f1d95bb1e9ed28bae552ad15f1f
[pr]: https://github.com/KMiri-rs/tgoskits/pull/1
[slab]: https://github.com/KMiri-rs/tgoskits/commit/65f16d399e945a3f1a05efee459d65181f21f6d9
[board]: https://github.com/KMiri-rs/tgoskits/blob/988be0af806a1f1d95bb1e9ed28bae552ad15f1f/os/arceos/kmiri/suite.sh
[app]: https://github.com/KMiri-rs/tgoskits/blob/988be0af806a1f1d95bb1e9ed28bae552ad15f1f/os/arceos/kmiri/src/main.rs
[lib]: https://github.com/KMiri-rs/tgoskits/blob/988be0af806a1f1d95bb1e9ed28bae552ad15f1f/test-suit/arceos/rust/src/lib.rs
[audit]: https://github.com/KMiri-rs/tgoskits/blob/988be0af806a1f1d95bb1e9ed28bae552ad15f1f/os/arceos/kmiri/port-audit.toml
