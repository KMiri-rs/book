# StarryOS 的 KMiri 适配

StarryOS 使用 ArceOS 作为内核运行时，因此可以复用 [ArceOS 的单核板](arceos.md)。
主核完成初始化后，可以直接运行 StarryOS 内核白盒测试。要验证进程管理，还要从
根文件系统找到 `/init`，加载 ELF，创建 PID 1，再让进程通过系统调用或异常回到内核。
仅看到 `Primary CPU 0 init OK.` 还无法判断 StarryOS 的进程管理是否工作。

本文记录 TGOSKits 的 `adapt/starryos` 分支（`fbcc39dca`）和 KMiri 的
`6ce313374`，起点是 ArceOS 适配提交 `988be0af8`。源码路径相对于 `tgoskits/`，命令在 KMiri 聚合仓库根目录执行。

## 测试结果

在 RISC-V 单核板上用默认的 Stacked Borrows、固定种子 0 运行。以下两个系统用例都从
`test-suit/starryos/qemu/standard/` 获取输入，分别从头启动一次内核。

| 用例 | 内核实际处理的事件 | 观测到的终止状态 | 结果 |
| --- | --- | --- | --- |
| `pid1-exit-thread` | `getpid() = 1`，随后执行 `exit(37)` | `Attempted to kill init! exitcode=0x00002500` | 通过 |
| `pid1-fault` | `mmap` 返回 `0x5000`，`getpid() = 1`，向该地址写入时收到 SIGSEGV | `Attempted to kill init! exitcode=0x0000008b` | 通过 |

这里的通过指 **KMiri 用户脚本驱动下的内核行为符合原用例判据**。
真实的 ELF 由 StarryOS 装载，用户态系统调用和访存请求由脚本驱动。
本次没有执行用户程序的机器码，也没有运行整个 StarryOS 测试套件。
原生 RISC-V 和 KMiri 配置均通过 `starryos` 二进制类型检查。
共享板级代码另通过 ArceOS 的启动、工作线程休眠与唤醒回归。

## 系统测试与内核白盒测试

**KMiri 已跑通两个 PID 1 系统用例和两项内核分配审计测试。**
两条路径都依赖 ArceOS 运行时，但启动后的入口、测试输入和通过判据不同。

| 路径 | 实际入口与证据 | 当前状态 |
| --- | --- | --- |
| PID 1 系统测试 | `starryos` 二进制装载用例 ELF，核对系统调用、异常和进程终止状态 | 上述两项通过 |
| 内核白盒测试 | `starry-kernel` 的独立测试目标 `axtest_kernel` 注册内核内的测试函数，由 axtest 输出 KTAP | 共注册 323 项，选中 2 项，均通过 |
| 宿主组件测试 | Rust 测试框架对单独模块执行断言 | 可用于定位问题，不计入整核结果 |

### axtest_kernel 测什么

`axtest_kernel` 是 `os/StarryOS/kernel/Cargo.toml` 中声明的独立测试目标。
同一个镜像可以收集多个内核模块里的 `#[axtest::axtest]` 函数，直接调用内部接口，
检查分配审计、线程生命周期、块设备运行时和 vsock 事件等行为。它使用
`#![no_std]`、`#![no_main]` 和 `harness = false`。Cargo 负责编译和启动，
断言在目标内核的任务上下文中执行。这个入口不装载用户 ELF，也不创建 PID 1。

从聚合仓库根目录执行以下命令。第一条只做类型检查，第二条启动一次内核。

```sh
make -C kmiri starryos TEST=check-axtest
make -C kmiri starryos TEST=axtest-alloc
```

两项测试都来自 `os/StarryOS/kernel/src/alloc_audit_axtest.rs`，直接用
`Box::new` 和 `drop` 触发内核分配与释放。表中计数由原测试函数断言。

| 测试函数 | 验证内容 | KMiri 结果 |
| --- | --- | --- |
| `nested_scope_keeps_the_outer_count` | 外层分配一次后进入内层，内层计数为 0，外层仍为 1 | 通过 |
| `deallocations_are_counted_separately_from_allocations` | 作用域内分配并释放时计数为 1/1，持有到作用域结束时为 1/0 | 通过 |
| `scope_ending_on_one_cpu_keeps_counting_on_another` | 一个 CPU 结束审计时，另一 CPU 继续计数 | 未选取，单核上会直接返回 |

### 从内核启动到 KTAP 报告

1. `os/StarryOS/kmiri/run.sh` 使用 `cargo miri test -p starry-kernel --test axtest_kernel`，
   指定 RISC-V 裸机目标，启用 `axtest` 特性和 `--cfg axtest`。
   测试目标携带 `cfg(test)`，通过 `include!("root.rs")` 编入内核和模块内测试，
   同时避免在库中重复生成内核符号。特性还打开了分配审计和故障注入支持。
2. `miri_start` 经 ArceOS 单核板进入 `ax_runtime::rust_main`。内核初始化
   buddy-slab 分配器、地址空间、调度和中断，解包空 newc 归档并建立内存根。
   KMiri 为内核映像结束地址 `_ekernel` 提供布局符号，供模块代码取址。
3. 原生入口由 `#[axtest::tests]` 生成。KMiri 的测试入口调用同一个
   `init_kernel_test_services`，初始化 cgroup、stop_machine、陷阱处理和 epoll
   通知线程，再调用原 axtest 执行器。板级配置收集 `.axtest_array` 测试描述符
   和 `.axtest_mod_hooks` 模块钩子。执行器的 `with_cases` 按完整模块路径与函数名
   筛选，计算 KTAP 计划和调度测试使用同一份名单。
4. 内核检查选中数和通过数后关机。运行器要求退出码为 0，并核对启动顺序、
   KTAP 计划、两条具名通过记录和汇总。空跑、漏跑、重复、跳过或 panic 都会失败。

在 `tgoskits/target/kmiri-starry/axtest-alloc.log` 中可看到以下记录（省略中间日志）。

```text
AXTEST_BEGIN total=2
KTAP version 1
1..2
ok 1 axtest_kernel::alloc_audit_axtest::nested_scope_keeps_the_outer_count
ok 2 axtest_kernel::alloc_audit_axtest::deallocations_are_counted_separately_from_allocations
AXTEST_SUMMARY pass=2 fail=0 skip=0 total=2
AXTEST_SUITE_OK
```

原生 RISC-V 与 KMiri 配置均通过了该目标的类型检查。KMiri 只运行了表中两项单核测试。其他内核模块、多核交错执行和覆盖率采集均未验证。

## axtest_kernel 的适配进度与优先级

**323 项中已在 KMiri 运行并通过 2 项（0.62%），其余 321 项尚未验证。**
上面的 KTAP 计划 `1..2` 只统计筛选后的用例。两个 PID 1 系统用例另计。

统计基于 TGOSKits `fbcc39dca` 的 `riscv64gc-unknown-none-elf` 目标，启用
`axtest` 特性和 `cfg(axtest)`。分别对原生和 KMiri 配置做 Rust 宏展开，
按完整模块路径和函数名核对 `.axtest_array` 中的描述符。两份名单完全相同，
共涉及 15 个顶层模块、75 个直接注册测试的模块。切换架构或特性后需重新统计。

### 模块优先级

`mm`、`task`、`file` 合计 241 项，占 74.6%。优先选择能在现有单核板上
检查内存所有权和对象生命周期的用例，再逐步引入调度、用户访存和设备依赖。
P0 至 P3 表示建议的先后顺序，难度为预估。同一模块内的用例可以分批推进。

| 优先级 | 顶层模块 | 注册数 | 主要验证内容 | 预计难度 |
| --- | --- | ---: | --- | --- |
| P0 | `alloc_audit_axtest` | 3 | 分配与释放审计，剩余 1 项需要多核 | 单核低，跨核高 |
| P0 | `mm` | 121 | 虚拟内存、写时复制（COW）、页表和映射生命周期 | 中至高 |
| P0 | `file` | 44 | 文件描述符、管道、epoll 和 timerfd | 中 |
| P1 | `task` | 76 | 进程、线程、调度、futex 和定时器 | 中至高 |
| P1 | `syscall` | 23 | 文件系统、内存和进程系统调用 | 中 |
| P1 | `thread_lifecycle_axtest` | 4 | 线程资源创建、失败回滚和地址空间切换 | 中 |
| P1 | `ipc` | 1 | 共享内存生命周期 | 中 |
| P1 | `tracepoint` | 1 | 回调执行与锁状态 | 低 |
| P2 | `pseudofs` | 13 | procfs、设备文件、TTY 和 USB | 中至高 |
| P2 | `perf` | 7 | 软件性能事件与调度回调 | 中 |
| P2 | `compat` | 17 | DRM 同步对象、锁和事件清理 | 中至高 |
| P2 | `ebpf` | 5 | 用户内存读取及异常处理 | 高 |
| P2 | `vsock_event_axtest` | 1 | 虚拟套接字连接请求的事件分发 | 中 |
| P3 | `block_runtime_axtest` | 6 | 异步块设备读写 | 高 |
| P3 | `stop_machine` | 1 | 各 CPU 上的动作执行与同步 | 高 |
| | **合计** | **323** | | |

### 内存管理的推进顺序

建议从 `mm::aspace::vma` 的 15 项开始。先检查区间树修改和快照生命周期，
再检查页面索引与对象所有权，最后引入缺页、回收和跨核失效通知。
下表省略 `mm::` 前缀。单列子模块的用例不重复计入父模块。

| 优先级 | 子模块 | 注册数 | 关注点 |
| --- | --- | ---: | --- |
| P0 | `aspace::vma` | 15 | 区间分裂、合并和路径复制 |
| P0 | `aspace::backend::cow::page_index` | 3 | 页面所有权、弱引用失效 |
| P0 | `aspace::backend::shared::page_index` | 2 | 共享页面索引更新 |
| P0 | `aspace::objects` | 8 | 页面对象与引用生命周期 |
| P0 | `aspace::backend::frame_zero` | 1 | 页面清零是否影响相邻页帧 |
| P0 | `aspace::backend::linear` | 1 | 映射对象生命周期 |
| P0 | `aspace::backend::cow` | 34 | 写时复制、页面共享与释放 |
| P0 | `aspace::backend::shared` | 7 | 共享映射与解除映射 |
| P1 | `aspace::backend::file` | 2 | 文件页面缓存 |
| P1 | `aspace::lifecycle`（含子模块） | 21 | 页面回收、缺页处理与重试 |
| P1 | `aspace::mutation` | 9 | 映射变更与 TLB 同步 |
| P1 | `aspace`（直接注册） | 9 | 映射发布与回收 |
| P1 | `aspace::advice` | 2 | 内存策略与大页 |
| P1 | `aspace::domain` | 1 | 页表锁与中断状态 |
| P2 | `aspace::swap` | 3 | 页面换入换出 |
| P2 | `access` | 3 | 用户内存访问与内核文本修补 |
| | **合计** | **121** | |

### 文件与任务的推进顺序

`file` 先运行文件描述符表（16 项）和管道（20 项），检查引用计数、
析构顺序及读写端关闭行为。随后运行 timerfd（1 项）和 epoll（7 项），
验证时钟回调注销、延迟唤醒和等待队列清理。

`task` 的 76 项建议按以下顺序推进。

1. PID、进程身份、资源限制与线程状态。
2. 进程组、会话、父子关系与进程生命周期。
3. 线程创建失败回滚与进程地址空间所有权。
4. 定时器、信号与调度器交互。
5. 单核调度与上下文切换稳定后，集中运行 `task::futex` 的 23 项，检查等待、
   唤醒和重新休眠。

### 分阶段目标与 KMiri 依赖

下一步建议让运行脚本按模块或单个函数选择测试，复用执行器已有的精确名单，
便于单独复现失败。下表给出累计计划，实际进度以具名测试记录和 KTAP 汇总为准。

| 阶段 | 建议范围 | 累计目标 |
| --- | --- | ---: |
| 1 | VMA、页面索引、内存对象和地址选择 | 约 35 项 |
| 2 | COW、共享映射、文件描述符和管道 | 约 110 项 |
| 3 | 地址空间生命周期、进程、线程和系统调用 | 约 200 项 |
| 4 | futex、epoll、定时器和伪文件系统 | 约 260 项 |
| 5 | DRM、eBPF、块设备和多核同步 | 按平台能力逐项验证剩余用例 |

遇到依赖硬件或并发行为的测试时，先核对实际执行的代码路径。只在满足前置条件、
执行了目标断言后计入通过数。跨核分配审计在单核上会直接返回，就是一个例子。

| 需要扩展或验证的 KMiri 能力 | 受影响的测试 |
| --- | --- |
| 按用户页表访问非恒等映射的缓冲区 | `mm`、`syscall`、`ebpf` |
| 跨页访问、权限检查与缺页重试 | COW、共享映射、用户缓冲区 |
| 内核任务调度、阻塞与唤醒 | futex、pipe、epoll |
| 虚拟时钟与定时器中断 | perf、timerfd、调度器 |
| 多核执行、核间中断和跨核 TLB 失效通知 | stop_machine、跨核分配审计、页面回收 |
| 块设备模型与独立测试盘 | 异步块读写、涉及磁盘的换页路径 |

## 继续扩展系统测试

先让脚本能够读写非恒等映射的用户缓冲区，验证跨页复制、权限变化和缺页重试。
再用文件读写验证内核与用户态之间的数据往返。另一条可独立推进的路径是
`pid1-exit`，需要创建同组线程，观察同伴线程仍存活时的 `exit_group` 和最终清理。
需要 shell、动态链接器或具体用户指令行为的用例仍保留 QEMU 验证。
这些方向都未计入上表的通过结果。

## 原生内核与 KMiri 的差异

| 环节 | StarryOS 原生 RISC-V 平台 | KMiri 单核板 | 覆盖范围 |
| --- | --- | --- | --- |
| 启动 | 固件、启动汇编和 someboot 交接 | `miri_start` 读引导记录，安装 CPU 本地数据，切到保留的启动栈 | 替换固件和早期汇编 |
| 主核运行时 | `ax_runtime::rust_main` | 在同一函数中初始化分配器、地址空间、调度器、设备和中断 | 复用 ArceOS |
| 分配与切栈 | buddy-slab 分配器，可使用带保护页的虚拟栈 | 32 MiB 物理池，原分配器向解释器登记对象，连续分配的栈绑定 KMiri 上下文 | 不验证虚拟栈保护页 |
| CPU 和中断 | 测试配置使用四个 hart | 保留 SMP 编译路径，仅 CPU 0 上线，定时器经原 IRQ 分发 | 不验证跨核 IPI |
| 地址空间 | SATP 指向 Sv39 根，硬件查表和缓存 | 内核建立三级页表，软件记录当前根并检查用户访问权限 | 无硬件 TLB 和 ASID |
| 根文件系统 | 引导参数和宿主提供的 initramfs | 系统测试读取相同的 `quiet rdinit=/init`，由内核解包 newc 并选择内存根 | 不依赖块设备 |
| 内核服务 | 原生链接段、动态调试、模块和设备 | 收集构造函数、作用域变量与跟踪点，调试输出走普通日志 | 不修补原生指令，不调用 C 模块打印回调 |
| 进程启动 | `init_candidates` 挂载伪文件系统，装载 ELF，创建初始线程 | 运行同一入口，使用用例 C 源码编译出的静态 ELF | 不使用宿主测试框架 |
| 用户执行 | CPU 执行 ELF 中的 RISC-V 指令 | 在返回用户态的位置调用 `kern_miri_user_step`，按脚本发出操作 | 不执行 libc、打印语句和用户机器码 |
| 设备 | 按平台提供串口、磁盘和网卡 | HAL 输出控制台，内存根，网络回环接口 | 无串口 TTY、外部网络、VirtIO 和 DMA |

## 从已有端口到 PID 1

1. **把板级代码与测试应用分开。** `os/arceos/kmiri` 导出共享板级库。
   `os/StarryOS/starryos/src/main.rs` 只增加解释器入口。运行器选择
   `-p starryos --bin starryos`，保留 StarryOS 的 `main` 和
   `os/StarryOS/kernel/src/entry.rs` 中的启动逻辑。
2. **按引导协议交付根文件系统。** KMiri v1 记录的第 8、9 号字给出命令行指针
   和长度，第 10、11 号字给出归档物理地址和长度。平台只允许领取归档一次，
   解包后保留解释器拥有的物理区间。内核根据根文件系统类型选择 `rdinit`。
3. **让原装载器建立进程映射。** KMiri 内置页表为四级，与 Sv39 的层数及描述符
   不同。因此 `kmiri.toml` 设置 `page_table = false`，由内核管理 Sv39 页表。
   原生信号返回页由汇编提供，解释器路径提供同样的 `li a7, 139` 和 `ecall`
   编码，装载器仍负责映射只读可执行页。
4. **在特权级切换处连接用户脚本。** `components/axcpu/src/arch/riscv64/uspace/kmiri.rs`
   用当前任务的解释器上下文区分进程执行进度。系统调用号写入 `a7`，参数写入
   `a0..a5`，返回值交给下一步的 `expect` 检查。用户读写先检查当前页表的
   有效位、用户位和访问权限。缺页交给 StarryOS 的 `handle_user_page_fault`，
   信号种类和退出状态由内核决定。成功读写目前要求单页恒等映射。

## PID 1 系统测试的运行与判定

```sh
make -C kmiri starryos TEST=check
make -C kmiri starryos TEST=pid1-exit-thread
make -C kmiri starryos TEST=pid1-fault
```

使用聚合仓库的 Rust 工具链、`riscv64gc-unknown-none-elf` 目标、
`riscv64-linux-musl-gcc`、libclang、GNU cpio 和 Python 3.11 以上版本。
省略 `TEST` 时运行 `pid1-fault`。每次独立启动，日志保存在
`tgoskits/target/kmiri-starry/<用例>.log`。

`os/StarryOS/kmiri/run.sh` 从 `test-suit/starryos/qemu/standard/<用例>/`
读取三份输入。原始 `init/src/main.c` 生成静态 ELF，`kmiri.steps.toml`
描述待执行的用户操作，`qemu-riscv64.toml` 提供命令行以及成功、失败正则。
修改 C 用例时需要同步审查脚本。这里只验证两个独立 PID 1 用例里的内核行为，
无法据此推断整个 `system`、OpenRC、板卡测试或多线程 `pid1-exit` 的结果。

### 为什么 panic 也能通过

这两项测试都要求最后一个 init 线程退出。StarryOS 在
`os/StarryOS/kernel/src/task/ops.rs` 中识别到 PID 1 后会主动 panic。
运行器要求看到启动、解包、内存根、装载 ELF 和激活 PID 1 的有序日志，
再核对 `getpid()` 的返回值和终止原因。只有匹配原测试成功条件且没有失败标志、
解释器错误或 UB 时，板级关机状态 1 才能转换为用例成功。任意提前 panic 或超时都会失败。

* `pid1-exit-thread` 使用 RISC-V 系统调用 93，即 `exit(37)`。退出状态为
  `37 << 8 = 0x00002500`。另一个用例 `pid1-exit` 需要创建同组线程再调用
  `exit_group`，即使预期退出码一样也不能合并计数。
* `pid1-fault` 先用 `mmap` 创建 4096 字节的匿名私有 `PROT_NONE` 映射，
  检查 PID 为 1，然后向返回的地址写一个字节。要求内核报告同步 SIGSEGV，
  且异常地址与写入地址一致。预期状态为 `0x0000008b`，低七位是信号 11。

下面是 `pid1-fault` 的关键日志，省略时间戳、进程描述和寄存器转储。

```text
StarryOS KMiri: init ELF loaded
StarryOS KMiri: activating PID 1
[kmiri user] step 0: syscall 222(0x0, 0x1000, 0x0, 0x22, 0xffffffffffffffff, 0x0)
[kmiri user] step 0: returned 20480 (0x1000, 0x0, 0x22)
[kmiri user] step 1: syscall 172()
[kmiri user] step 1: returned 1
[kmiri user] step 2: asks to write 1 bytes at 0x5000
synchronous SIGSEGV memory fault at VA:0x5000 PageFaultFlags(WRITE | USER)
Attempted to kill init! exitcode=0x0000008b
```

`20480` 是 `0x5000` 的十进制表示。校验器比较本次映射返回值、写入地址和缺页地址，
不固定要求分配到 `0x5000`。单核板没有串口 TTY，内核会提示未能打开
`/dev/console`，并按原有逻辑继续启动。控制台日志来自 HAL 和解释器。

## 适配期间的未定义行为

| 首次暴露位置 | 原因 | 修复与回归 |
| --- | --- | --- |
| 命令行解析 | 把指针按整数读取后再转回指针，丢失了分配来源 | 按启动协议区分命令行指针与归档物理地址，见 `92c9ea052` |
| 伪文件系统取得当前文件系统上下文 | 从只覆盖对象头的共享引用计算后方数据指针 | 从整块分配的原始指针计算偏移，以 64 字节对齐数据验证读写，见 `d06615a3f` |
| 为 PID 1 安装文件描述符表 | 对独立静态变量与链接段数组做跨分配指针相减 | 每个注册项保留唯一标识，按身份核对槽位，见 `334af7599` |
| axtest 首次输出 KTAP 计划前 | 打印回调经整数存储并直接转换回函数指针，调用时缺少指针来源 | 用 `AtomicPtr<()>` 保存回调，见 `ad9a61ceb` |
| 单独测试空注册表 | 零个槽位产生零字节布局，违反全局分配器约定 | 空表只保存对齐的悬空指针，不申请或释放存储，见 `aebeae45e` |

空注册表问题由组件级 Miri 回归发现。完整诊断保留在相应 TGOSKits 提交说明中。
