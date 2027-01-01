# Redox 的 KMiri 适配
r[redox.overview]

各阶段的仓库分工、依赖和验收条件见 [Redox 适配路线图](redox-roadmap.md)。

内核从 Redox `f01a561d` 切出 `kmiri-kernel`。已验证 x86-64 单核和双核、AArch64 单核，使用
`nightly-2026-11-16` 和仓库内 KMiri。若工具链尚未安装 fork，在聚合仓库执行
`(cd kmiri && ./miri install)`。构建脚本需要 NASM。涉及原始库 fork 的用例还需固定版本的 `rustc-dev`。未显式指定 `MIRI` 时，[启动脚本][fork-run]为这些用例调用[带帧快照补丁的构建流程](../core-design/kernel-userspace.md#r-kernel-userspace.snapshot)。

## 定向回归
r[redox.regression]

在 Redox 目录按需选择单行运行。脚本固定 seed 0、Tree Borrows、permissive
provenance 和本目录的机器描述。每个模块都核对命中数。libtest 使用宿主分配器，
裸机入口使用内核分配器。两者均解释 kernel 二进制的 MIR。

| 阶段 | 命令 | 已验证的行为 |
| --- | --- | --- |
| 通用整数 | `./kmiri.sh integer` | 1 项，整数类型宏 |
| 内存图 | `./kmiri.sh memory` | 2 项，合并相邻、重叠和重复区间，保留不同种类 |
| 设备树 | `./kmiri.sh dtb` | 9 项，地址翻译、边界拒绝和保留区解析 |
| 串口参数 | `./kmiri.sh uart` | 1 项，Meson 921600 波特率分频 |
| 调度策略 | `./kmiri.sh scheduler` | 1 项，模拟两个 CPU 的工作窃取，核对队列和阻塞任务 |
| AArch64 设备树 | `./kmiri.sh arm-dtb` | 1 项，嵌套总线中断域继承 |
| AArch64 CPU 拓扑 | `./kmiri.sh topology` | 3 项，MPIDR 解析、掩码及启动 CPU 描述 |
| AArch64 PSCI | `./kmiri.sh psci` | 1 项，检查设备树指定的调用方式 |
| RMM 内存区域 | `./kmiri.sh rmm-areas` | 1 项，不连续物理内存区域的切分 |
| RMM | `./kmiri.sh rmm-x86`、`./kmiri.sh rmm-riscv` | 1 + 3 项，x86-64 与 Sv39、Sv48、Sv57 地址合法性 |
| syscall | `./kmiri.sh sigabi` | 1 项，信号掩码，未开启 Loom |
| 裸机 | `./kmiri.sh boot` | 内存、堆、单核切换、显式唤醒和定时器唤醒 |
| 用户态 | `./kmiri.sh user` | 原生 kmain、引导页、元数据保护、系统调用和控制台，12 步 |

按上游 `6875d39e` 中启用的 `#[test]` 函数去重，内核 src 下 19 项，
分为 x86-64 的 14 项和 AArch64 额外 5 项。另有 RMM 5 项和 syscall 1 项，合计 25 项。
合并前为 29 项。上游调整了设备树和 UART 用例，注释掉的测试不计入。
本次复测了 9 项通用设备树、1 项 AArch64 设备树、1 项 UART、1 项工作窃取和 2 项 RMM 测试（区域切分和地址合法性）。
所有用例按模块过滤，均无需内核启动。AArch64 测试使用空的从核跳板符号区间，
原有大小检查会拒绝它。RMM 在宿主目标上运行各架构地址计算。设备树样本来自
上游 testdata，串口参数测试未触发 MMIO，工作窃取测试未启动第二个物理 CPU。

表末两行各自启动一次内核，另行计数。上游 Makefile 的 test、test-gui、
test-relibc 和 test-acid 依赖 Redoxer 和系统镜像，未接入这两条路径。
其中 test-acid 默认列出 5 个基准，未计入单元测试。

## 新增子模块的测例与 UB 分布
r[redox.coverage]

运行原始 relibc 的 `unistd/ftruncate` 首次暴露 **1 处[运行时 UB](#r-redox.ub.fs-meta)**，根因位于内核仓库的共享 syscall 库。Phase 0 运行 `c2rust` 转译的 `fcntl/fcntl` 另首次暴露 **1 处[可变参数类型不匹配 UB](#r-redox.ub.fcntl-vaarg)**，根因位于 `relibc` 的 `fcntl` 入口。编译 relibc 原始 Rust 实现时另发现 **1 处[常量求值 UB](#r-redox.ub.pthread)**。
清单外的工作线程用例和主线程回归另暴露两处运行时 UB，分别发生在 [TCB 初始化](redox-userspace-support/fork.md#r-redox.user.fork.worker.tcb)和 [join 释放 TCB](redox-userspace-support/fork.md#r-redox.user.fork.worker.join)。
常量求值错误在测试启动前就阻止了编译，因此只计入适配阶段统计，不归到某个系统测试名下。

### 经过 Redox 内核的系统测试
r[redox.coverage.system]

[`redox-os/config/auto-test.toml`][config] 列出三个套件。按下表口径，**2,536 项运行时候选中，已有 15 个 Rust 等价/转译场景（10 项手写 + 5 项 Phase 0 `c2rust` 试点）在 KMiri 下跑通，原始 C/C++ 程序跑通 0 项**。
这十五个场景均经过 Redox 内核启动、调度、系统调用和任务退出。每个场景重复运行两轮只计一次。

| 测试套件 | 清单总数 | 编译与命名空间检查 | 运行时候选 | 原件跑通 | 等价/转译跑通 | 通过数 / 清单总数 | 通过数 / 运行时候选 | 新增 UB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| ACID | 49 | 0 | 49 | 0 | 1 | 2.041% | 2.041% | 0 |
| relibc-tests | 316 | 0 | 316 | 0 | 13 | 4.114% | 4.114% | 2 |
| Sortix os-test | 6,088 | 3,917 | 2,171 | 0 | 1 | 0.016% | 0.046% | 0 |
| **合计** | **6,453** | **3,917** | **2,536** | **0** | **15** | **0.232%** | **0.591%** | **2** |

按[用户态阶段 3 的实际执行路径](redox-userspace-support.md#r-redox.user.library.coverage)统计，默认清单内的 15 个 ID 中有 14 个调用原始 relibc。relibc 套件的 13 项（含 Phase 0 的 5 项 `c2rust` 试点，见 [Phase 0 适配记录](../kernel-userspace-redesign/phase0.md#r-userspace-redesign.phase0.overview)）和 Sortix 的单调时钟测试达到 L1。[管道测试](redox-userspace-support/fork.md#r-redox.user.fork.pipe)覆盖单线程父子分支和写时复制。ACID 的非法地址测试保留原始 Redox syscall 接口，按 `raw-abi` 单列。上表仍按已有 Rust 场景统计，升级路径不增加测试总数。

**清单外用例。** [单项运行器][runner]另外注册了第 16 个 ID `relibc/pthread/thread_fork`。在 [relibc 测试目录][thread-manifest]查询 `make -f Makefile.kmiri.mk CASE=pthread/thread_fork` 返回 `No Redox test selected for CASE=pthread/thread_fork`。上游有 C 源文件，默认 Redox 清单未选中它。[Rust 翻译两轮通过](redox-userspace-support/fork.md#r-redox.user.fork.worker.futex)，等级待审，故不改变上表的分子和分母。`main_fork` 和嵌套调用是补充回归。

“运行时候选”按测试入口分类，尚未逐项确认是否触发系统调用。两个百分比衡量等价/转译场景覆盖面，不能用作原始套件通过率。
UB 只统计实际跑通这些场景时首次暴露的独立根因。

| 套件 | 已跑通的等价/转译场景 ID（相对套件名） | 主要判据 |
| --- | --- | --- |
| ACID | `efault` | 非法写缓冲区返回 EFAULT |
| relibc-tests | `unistd/write`、`unistd/pipe` | 输出字节、管道描述符继承与 EOF |
| relibc-tests | `unistd/dup`、`fcntl/fcntl`（`c2rust`） | 描述符共享偏移、`F_DUPFD` 复制与重定向写入 |
| relibc-tests | `fcntl/create` | 创建文件、写入 13 字节、重开后核对内容和 EOF |
| relibc-tests | `unistd/fsync`、`unistd/ftruncate` | 在线 RedoxFS 同步、重开读回、扩展到 100 字节和只读拒绝 |
| relibc-tests | `time/gettimeofday`、`sys_mman/mmap`、`sys_mman/posix_madvise`（`c2rust`） | 时间换算、页映射隔离与 `posix_madvise` 有效/无效建议约定 |
| relibc-tests | `string/strlen`、`stdio/sprintf`、`sys_uio/basic`（`c2rust`） | 字符串长度边界、`sprintf`/`snprintf` 截断、管道 `writev`/`readv` 与 4 项 `EINVAL` 检查 |
| Sortix os-test | `basic/time/clock_gettime` | 单调时钟调用成功，秒和纳秒字段合法 |

**清单来源与去重规则**

- [ACID 7bac8bcf][acid] 按 x86-64 Redox 下 `tests.insert` 注册的不同名称计数。组合入口按一个名称计，另有 10 个 `benches` 入口。源码配方的 `cargo test` 使用另一份清单，未并入 49 项。
- 在 [`Redox/relibc/tests`][manifest] 运行 `make -f Makefile.kmiri.mk`，默认配置有 324 个二进制路径（208 项比对输出、116 项只查退出状态）。按 `source` 去重后得到 316 个程序，分类见下表。纯静态配置与默认配置重叠。
- [Sortix os-test a9a7b87c][sortix] 按 `misc/suites.list` 中 15 个目录和 `misc/GNUmakefile.shared` 的规则清点。扣除 `include` 的 3,758 项编译检查和 `namespace` 的 159 项命名空间检查，剩余 2,171 项。Redox 的 [`recipes/tests/os-test-bins/recipe.toml`][recipe] 跳过其中 5 项可能挂起的测试，表中保留这些候选。按该跳过策略，Sortix 剩 2,166 项，三个套件共 2,531 项。
- ACID 和 Sortix 采用 [`Redox/redox-os/scripts/kmiri-case.py`][runner] 记录的上游版本。运行器使用 `acid/`、`relibc/` 和 `os-test/` 前缀选择场景。下表中的八个 relibc 等价场景已经计入上表。

### 子模块自身的测例
r[redox.coverage.modules]

Cookbook 的 15 项是宿主构建工具单测，与上述十个系统测试场景分开统计。UB 列的 0 仅覆盖已运行部分，未执行的类别用“—”表示。

| 子模块 | 测例类别 | 测例数量 | 已适配 | 新增 UB | 判据或限制 |
| --- | --- | ---: | ---: | ---: | --- |
| redox-os | Cookbook 宿主工具单测 | 15 | 0 | — | 配置 6、配方 7、构建和文件操作各 1 |
| relibc | Rust 单元测试 | 64 | 0 | — | I/O 44、Redox exec 13、C 向量 3、网络查询 3、时间解析 1 |
| relibc | C 程序，核对标准输出 | 200 | 原件 0，等价/转译 10 | 2 | `unistd/dup`、`unistd/write`、`unistd/pipe`、`unistd/fsync`、`unistd/ftruncate`、`fcntl/create`、`string/strlen`、`stdio/sprintf`、`fcntl/fcntl`、`sys_uio/basic` |
| relibc | C 程序，仅检查退出状态 | 116 | 原件 0，等价/转译 3 | 0 | `time/gettimeofday`、`sys_mman/mmap`、`sys_mman/posix_madvise` |
| relibc | C 程序，交互输入 | 0 | 0 | — | Redox 配置排除依赖 expect 的 getpass |
| redoxfs | 上游库内单元测试 | 38 | 4 | 0 | 目录追加、空目录、H-tree 分裂、删除至空 |
| redoxfs | 上游集成测试，直接使用内存盘 | 3 | 0 | — | 批量文件操作和两项重命名测试 |
| redoxfs | 上游集成测试，依赖挂载 | 7 | 0 | — | 调用 `with_mounted`，含 Redox 专属 mmap |
| redoxfs | 新增内存盘测试 | 2 | 2 | 0 | 重命名和删除后重开、空间不足回滚 |
| redoxfs | 新增文件资源和请求分派测试 | 2 | 2 | 0 | `independent_file_handles`、`scheme_roundtrip` |
| redoxfs | 新增内核请求重放 | 1 | 1 | 0 | `replay_kernel_requests` 需要内核录制的日志 |
| **redoxfs 小计** | **上游 48 项，新增 5 项** | **53** | **9** | **0** | **8 项独立运行，1 项依赖录制输入** |

**统计口径。** 以 `redox-os@f4f7324f6`、`relibc@d2853818`、`redoxfs@7630be7` 为准。
Rust 测例按仓库跟踪的源码中独立的 `#[test]` 和 `#[pollster::test]` 声明清点，
包括受目标条件限制的测试，不含注释和文档示例。RedoxFS 以上游 `581378a` 为基线。
`scheme/live`、`scheme/live-offsets`、`scheme/live-disconnect` 另计为三项启动内核的在线联调，
不并入 RedoxFS 的 53 项 Rust 测试。

## 裸机路径与判据
r[redox.boot]

`miri_start` 从 argv 后的 v1 表读取内存图、控制台、初始页表和内存盘范围。
用默认 16 MiB 映像和 128 MiB 机器，保持默认 CPU-local 大小。
映像从 0xffff_ffff_8000_0000 开始，MIR 没有 ELF text 和 rodata 分段。
配置里已有的汇编标签只用于取址。入口绕过引导汇编、GDT、IDT 和原生设备探测。

1. 由 Redox 的 `startup::memory::init` 裁剪保留区，RMM 建表并切换根。
   BumpAllocator 交出页帧时先登记再清零。检查页对齐、初值和读回值。
2. 在直映区外另建可写映射。先验证无映射，再从别名读、写，从直映地址核对，
   撤销后检查软件查表失败。没有在撤销后故意访问无效地址。
3. 执行 `numa::init` 和 `memory::init_mm`。分配、写入、释放并再次申请清零帧，
   核对已用帧计数、物理地址复用及旧内容消失。

4. 内核堆映射完成后登记虚拟连续的内存池。分配和释放时传递对象的实际大小、
   对齐和机器返回的指针。用 8192 字节的 Vec 触及第二页并释放。
5. 在独立 BSP 栈上运行。无引导盘时通过 `context::init`、`spawn`、`wakeup_context`
   和 `switch` 进入内核线程。它阻塞后由空闲任务显式唤醒，第二次阻塞带有截止时间。
   关中断等到期，确认还没有投递，再原子地开中断并等待。入口撤销定时器、调用
   `tick`，空闲任务随后调度，Redox 从计时队列取出任务。检查只投递一次、任务执行到
   第三步且 wake 已清空。这条路径未测试周期抢占。

两种裸机回归都必须正常关机并输出相应阶段的成功标记。内核 panic 返回 2，
解释器失败和空跑都会使脚本失败。单次裸机回归在开发机上约需两分钟。

## 用户态测试入口
r[redox.userspace-entry]

[Redox 用户态测试与内核切换](redox-userspace-support.md)介绍两种运行方式。用 [`./kmiri.sh user`](redox-userspace-support.md#r-redox.user.script) 重放预设的内存操作和系统调用，或用 [`./kmiri.sh program`](redox-userspace-support.md#r-redox.user.write) 解释 Rust 程序，在调用点切换到内核并接收返回值。后者可选择原始 relibc 实现，也可运行系统调用对照版本。

[原测试的哪些行还能执行](redox-userspace-support.md#r-redox.user.port.source)对照了同一份测试的脚本、Rust 系统调用和原始 relibc 三条路径。解释 Rust MIR 时仍需接入运行环境。`--libc original` 表示调用原始库实现，统计时仍要区分 Rust 翻译入口和上游 C 原件。

## 多核、架构与设备
r[redox.machine]

### 双核启动
r[redox.machine.smp]

`./kmiri.sh smp` 独立启动两个 CPU，验证各自的页表根和空闲上下文。CPU 0 通过远端队列唤醒 CPU 1 的任务，再检查 IPI 和 TLB 应答。块设备的中断和 DMA 由[单独的板级测试](#r-redox.machine.block)覆盖。此处没有启动发行版用户态驱动，也未验证用户态中断。

### AArch64 引导
r[redox.machine.arm]

在 Redox 下用 `./kmiri.sh arm-boot` 检查页映射、堆和调度，用 `./kmiri.sh arm-user` 检查用户态引导与系统调用。再运行 `./kmiri.sh arm-console` 检查 Rust 控制台程序两轮退出和回收。三个入口均使用单核，和上表中的 5 项 AArch64 解析单测分开计数。原生构建可用 `cargo check --locked -Zbuild-std=core,alloc --bin kernel --target aarch64-unknown-linux-gnu` 检查。

### 块设备
r[redox.machine.block]

`./kmiri.sh block` 只在命令行标记为 block 时执行。成功日志依次包含 `Redox block cancellation OK`、`Redox block IRQ and IOERR OK` 和 `Redox block DMA released`。磁盘由解释器初始化，测试不读写宿主块设备。

## 适配期间的未定义行为
r[redox.ub]

从 Redox 分支起点 `f01a561d` 起，共记录 **8 处独立 UB**。其中 7 处由 KMiri 在运行时发现，1 处由 rustc 在编译 relibc 的常量求值阶段发现。
按首次暴露的独立根因计数，同一宏的多次展开和同一问题的重复运行都只计一次。

| 首次暴露阶段 | UB 数量 | 案例与修复位置 |
| --- | ---: | --- |
| 前期单元测试 | 1 | [01 工作窃取夹具](#r-redox.ub.work-stealing) · `bf4a35ed` |
| 前期单核启动 | 2 | [02 SRAT 初始化](#r-redox.ub.srat) · `658c581b`， [03 任务入口](#r-redox.ub.task-entry) · `f80b5c0e` |
| 路线图 0、1、2A（系统调用对照）、2B、3、4、5 | 各 0 | [逐阶段统计与验证范围](redox-roadmap.md#r-redox.roadmap.scope) |
| 2A 扩展：编译 relibc 原始实现 | 1 | [04 pthread 布局检查](#r-redox.ub.pthread) · relibc `e33efe2c` |
| 2A 扩展：运行原始 relibc | 1 | [05 文件调用元数据对齐](#r-redox.ub.fs-meta) · Redox `54bcd759` |
| 2A 扩展：启动工作线程 | 1 | [06 适配层保存的 TCB 指针失效](redox-userspace-support/fork.md#r-redox.user.fork.worker.tcb) · relibc `d61c55c3` |
| 2A 扩展：主线程回收工作线程 | 1 | [07 join 释放受保护的线程记录](redox-userspace-support/fork.md#r-redox.user.fork.worker.join) · relibc `b55a77cc` |
| Phase 0：运行 `c2rust` 转译的 `fcntl/fcntl` | 1 | [08 fcntl 可变参数类型不匹配](#r-redox.ub.fcntl-vaarg) · relibc `c6e1d694` |
| **合计** | **8** | 运行时 7 处，编译期 1 处 |

其中第 06 项发生在临时构建的线程适配代码中。第 07 项涉及 relibc 的线程回收实现。解释器的[局部变量时钟误报](redox-userspace-support/fork.md#r-redox.user.fork.local.clock)、定时中断未注册和写时复制后的 futex 唤醒失败均未计为程序 UB。

分支起点已包含的 RMM 非对齐访问修复
`89b24c4a` 不计入本轮。初始帧引用计数断言（`2ca9165b`）、浮点状态缓冲区泄漏
（`24535021`）以及服务断开的断言失败均单独记录。阶段计数为 0 表示没有新报告。

**如何核对诊断。** 各例均可展开查看完整输出。01–03 和 05 保留 KMiri 的运行时诊断，04 保留 rustc 的六条 `E0080`。行号、地址与标签对应当时的源码和运行。
前两例按当次 Miri 的实验性 Tree Borrows 模型解释。可在聚合仓库执行
`git -C Redox show <提交号>` 对照修复前后的代码。

**如何复现。** 01–03 的 PoC 只在 Miri 中运行。04 只需编译，命令见该节。将单段代码保存为
`/tmp/poc.rs`，在已有 release 解释器和对应 Miri sysroot 的聚合仓库中执行以下命令。

```sh
cd kmiri
toolchain=$(rustup show active-toolchain | cut -d' ' -f1)
export LD_LIBRARY_PATH="$(rustc --print sysroot)/lib:${LD_LIBRARY_PATH:-}"
target/release/miri --sysroot "${XDG_CACHE_HOME:-$HOME/.cache}/miri/$toolchain" \
    --edition=2024 -Zmiri-seed=0 -Zmiri-tree-borrows -Zmiri-permissive-provenance /tmp/poc.rs
```

前三个最小 PoC 均在 `nightly-2026-11-16` 对应的解释器上触发了同类错误，按各例说明修正后均正常退出。
复现时比较触发操作和失效机制，分配编号和地址可以不同。

### 工作窃取夹具发布的 CPU 指针失效
r[redox.ub.work-stealing]

**原始诊断输出**

在 `test_work_stealing` 中，`select_next_context` 读取另一颗模拟 CPU 的 `stealable` 标志时失败。

```text
error: Undefined Behavior: read access through <152046> at alloc51037[0x171] is forbidden
    --> src/context/switch.rs:774:21
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include redox-ub/01.txt}}
```

</details>

**问题分析**

沿回溯从第 774 行的原子读取往前看，`setup_cpus` 在第 1400 行用 `ptr::from_mut(cpu)` 创建独占重借用，并把指针登记到 CPU 表。第 1406 行又通过原来的引用执行 `store(true, Relaxed)`。在 Tree Borrows 中，这次写入让登记指针的标签 `<144809>` 在标志所在的字节上从 `Reserved` 变为 `Disabled`。随后队列扫描通过它的子标签 `<152046>` 读取同一字节，触发诊断。原子操作保证读写的原子性，仍需满足引用的访问权限。

**问题解决**

修复提交 `bf4a35ed` 将 `Box::leak` 的结果立即约束为 `&'static PercpuBlock`，用 `ptr::from_ref(cpu).cast_mut()` 适配登记接口。夹具和计数器重置函数都只保留共享引用，状态更新走原有内部可变性。调度器与测试断言保持不变。原生定向测试和 `./kmiri.sh scheduler` 均已通过。

**最小 PoC**

保留一次指针登记、一次原子写和一次经登记指针的读。修正时将 `&mut Cpu` 改成 `&Cpu`，并用 `from_ref` 代替 `from_mut`。

```rust,ignore
use std::sync::atomic::{AtomicBool, Ordering::Relaxed};

struct Cpu {
    stealable: AtomicBool,
}

fn main() {
    let cpu = &mut Cpu { stealable: AtomicBool::new(false) };
    let published = std::ptr::from_mut(cpu);
    cpu.stealable.store(true, Relaxed);
    let _ = unsafe { (*published).stealable.load(Relaxed) };
}
```

### 从共享 CPU 切片派生相邻可写区域
r[redox.ub.srat]

**原始诊断输出**

BSP 启动时，`numa::init` 调用 `acpi::srat::init`。即使没有 ACPI 表，也会初始化这些数组。诊断栈顶位于 `clone_from`，首个内核写入点是 `src/acpi/srat/mod.rs:64` 的 `memories.fill(...)`。

```text
error: Undefined Behavior: write access through <5841376> at alloc1950379[0x400] is forbidden
   --> /home/zjp/.rustup/toolchains/nightly-2026-11-16-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/clone.rs:249:9
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include redox-ub/02.txt}}
```

</details>

**问题分析**

域映射、CPU 表和内存描述符共用一块分配。前两段各预留 512 字节，第三段从偏移 `0x400` 开始。旧代码对 `cpus` 调用 `as_ptr()`，再越过 CPU 表并转换成 `*mut NumaMemory`。调用 `as_ptr()` 时形成的共享重借用带有 `Frozen` 标签 `<5841250>`。地址计算到达了目标区域，但转换为可变指针并未赋予写权限。第一次填充就被拒绝。

**问题解决**

修复提交 `658c581b` 从原始分配指针 `dom_node_map_ptr` 分别派生各段。内存描述符从 `dom_node_map_ptr.add(2 * numa::MAX_DOMAINS)` 转换得到，保持 1024 字节偏移。编译期断言保证 CPU 数量不超过预留容量。修复后 `./kmiri.sh boot` 通过 NUMA 初始化，继续完成伙伴分配器的帧复用检查。

**最小 PoC**

将三个区域各缩成一个 `u32`。最后一个元素仍在同一分配内。修正时用 `base.add(2)` 取得 `next`，让相邻区域各自从原始指针派生。

```rust,ignore
fn main() {
    let mut words = [0_u32; 3];
    let base = words.as_mut_ptr();
    unsafe {
        let cpus = std::slice::from_raw_parts_mut(base.add(1), 1);
        let next = cpus.as_ptr().add(1).cast_mut();
        let memories = std::slice::from_raw_parts_mut(next, 1);
        memories.fill(1);
    }
}
```

### 初始栈的任务入口丢失函数指针来源
r[redox.ub.task-entry]

**原始诊断输出**

x86-64 单核启动时，调度器首次切换到新建的内核任务。KMiri 的入口函数 `start` 在调用 `entry()` 时失败，任务函数尚未执行。

```text
error: Undefined Behavior: pointer not dereferenceable: pointer must point to some allocation, but got 0xffffffff80016723[noalloc] which is a dangling pointer (it has no provenance)
  --> src/startup/memory/kmiri/schedule.rs:68:9
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include redox-ub/03.txt}}
```

</details>

**问题分析**

创建上下文时，`setup_initial_call` 把 `func as usize` 写进初始栈。解释器入口随后把同一栈槽按 `extern "C" fn()` 读回。整数槽保留了地址位，却丢失了可调用指针的来源，因此间接调用的地址带有 `[noalloc]`。诊断针对 KMiri 以 Rust 读取并调用该栈槽的路径。

**问题解决**

修复提交 `f80b5c0e` 直接执行 `stack_top.cast::<extern "C" fn()>().write(func)`，使写入和读回的类型保持一致。x86-64 的栈槽仍占一个机器字，原生 `ret` 的布局不变。修复后 `./kmiri.sh boot` 可以执行工作任务，并通过显式唤醒与定时唤醒检查。

**最小 PoC**

用局部变量模拟一个初始栈槽，在最后一行间接调用时触发错误。修正时将槽声明为 `let slot: extern "C" fn() = worker;`，直接按函数指针类型读回。

```rust,ignore
extern "C" fn worker() {}

fn main() {
    let slot = worker as *const () as usize;
    let entry = unsafe { (&raw const slot).cast::<extern "C" fn()>().read() };
    entry();
}
```

### relibc 的 pthread 布局检查读取未初始化字节
r[redox.ub.pthread]

**原始诊断输出**

接入原始 relibc 时，rustc 在常量求值阶段拒绝编译 `pthread_assert_equal_size!` 的六次展开。此时内核和用户测试都还没有开始运行。

```text
error[E0080]: constructing invalid value of type [u8; 24]: at [4], encountered uninitialized memory, but expected an integer
  --> relibc/src/header/bits_pthread/mod.rs:75:51
```

<details><summary>展开六条完整原始诊断</summary>

```text
{{#include redox-ub/04.txt}}
```

</details>

**问题分析**

宏要验证导出的 pthread 类型与内部 Rust 类型大小和对齐一致。旧实现先用 `__relibc_internal_align: 0` 初始化联合体，再读取覆盖整个存储区的 `__relibc_internal_size` 字节数组，传给 `transmute`。
以 `pthread_barrier_t` 为例，赋值只初始化了开头 4 字节，读取 `[u8; 24]` 时，第一个无效字节位于下标 4。构造数组要求每个 `u8` 都已初始化，即使随后丢弃转换结果也会触发 UB。

`pthread_barrier_t`、`pthread_mutexattr_t`、`pthread_condattr_t`、`pthread_attr_t`、`pthread_mutex_t` 和 `pthread_cond_t` 共用这个宏，因此六条错误只计一处。

**问题解决**

[`relibc/src/header/bits_pthread/mod.rs`][pthread] 中的宏改用常量断言，分别比较两种类型的 `size_of` 和 `align_of`。启用 `check_against_libc_crate` 时，对 libc 类型也做相同检查。这样保留了编译期布局检查，整个过程无需构造联合体值或读取其存储。

**最小 PoC**

```rust,ignore
#[repr(C)]
union Attr { align: i32, bytes: [u8; 8] }
const _: [u8; 8] = unsafe { Attr { align: 0 }.bytes };
fn main() {}
```

保存为 `poc.rs`，运行 `rustc +nightly-2026-11-16 --emit=metadata poc.rs` 即可在下标 4 处复现 `E0080`。将常量行改为以下布局检查即可通过编译。

```rust,ignore
const _: () = {
    assert!(core::mem::size_of::<Attr>() == 8);
    assert!(core::mem::align_of::<Attr>() == 4);
};
```

**复测**

修复后，在 `Redox/relibc` 下执行以下目标库类型检查通过。该命令使用默认特性，包含 Redox 目标下的 `check_against_libc_crate` 对照检查。

```sh
cargo +nightly-2026-07-21 check --offline --locked --lib --target x86_64-unknown-redox -Zbuild-std=core,alloc
```

原先被阻塞的 [KMiri 原始库路径](redox-userspace-support.md#r-redox.user.program.modes) 也已完成编译，`unistd/write` 和 `fcntl/create` 分别运行两轮并正常退出。

### ftruncate 将未对齐的文件调用元数据借用为 u64 切片
r[redox.ub.fs-meta]

**原始诊断**

用户任务在 `unistd::ftruncate(fd, 100)` 中途停止。调用经过 relibc 的 Redox 平台实现和 [`redox_rt::sys::std_fs_call_wo`][std-fs]，在 `StdFsCallMeta::deref` 构造切片时触发了 KMiri 的对齐检查。

<details><summary>展开完整原始诊断</summary>

```text
{{#include redox-ub/05.txt}}
```

</details>

**原因**

诊断中的 `relibc/syscall/src/data.rs` 是临时构建目录里的副本。[`relibc/kmiri/prepare.py`][setup] 从 Redox 内核仓库的 `syscall/src` 复制源码。原有 `#[repr(C, packed)]` 只保证结构体按 1 字节对齐。即使两个参数的相对偏移都是 8 的倍数，结构体起始地址仍可能未对齐。把它转换为指针后调用 `slice::from_raw_parts` 构造 `&[u64]` 时就要求地址满足目标平台的对齐要求。可变切片有相同的约束。

**最小复现**

在 x86-64 上用 Miri 运行以下代码。外层结构体按 8 字节对齐，首字节使内层打包结构体的地址偏移 1 字节。

```rust,ignore
#[repr(C, packed)]
struct Meta(u8, [u8; 7], u64, u64);

#[repr(C, align(8))]
struct Slot(u8, Meta);

fn main() {
    let slot = Slot(0, Meta(0, [0; 7], 100, 0));
    let ptr = (&raw const slot.1).cast::<u64>();
    let _words = unsafe { core::slice::from_raw_parts(ptr, 3) };
}
```

实测以上代码在 KMiri 下报告需要 8 字节对齐而实际为 1。仅将 `Meta` 改为 `#[repr(C)]` 后，同一示例正常退出。

**修复与复测**

Redox 提交 `54bcd759` 将 [`StdFsCallMeta`][metadata] 改为 `#[repr(C)]`。已有的 7 个保留字节填满首个字，编译期断言检查结构体对齐与 `u64` 相同、总长 24 字节、两个参数偏移为 8 和 16。传输布局保持不变。

按[原始库命令](redox-userspace-support.md#r-redox.user.program.modes)串行复测。两个结果文件中 [`Redox/syscall/src/data.rs`][metadata] 的 SHA-256 均与修复提交一致。`ftruncate` 和 `fsync` 各通过两轮 L1 检查，每轮回收后均为 277 帧。两者共用文件调用元数据，只统计一处根因。

### fcntl 按 64 位整数读取 C 调用方传入的 32 位可变参数
r[redox.ub.fcntl-vaarg]

**原始诊断输出**

Phase 0 运行由 `c2rust` 转译的 `relibc/fcntl/fcntl`（在线 RedoxFS）时，程序执行 `fcntl(newfd, F_DUPFD, 0)` 进入 `relibc::header::fcntl::fcntl`，KMiri 立即报告可变参数类型不匹配：

```text
error: user program error: va_arg type mismatch: requested `u64` is incompatible with next argument of type `i32`
   --> relibc/src/header/fcntl/mod.rs:124:53
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include redox-ub/08.txt}}
```

</details>

**原因**

`relibc/src/header/fcntl/mod.rs` 原实现用单个 `match` 分支处理 `F_DUPFD`、`F_DUPFD_CLOEXEC`、`F_SETFD`、`F_SETFL` 以及 6 个文件锁命令，一律调用 `__valist.next_arg::<c_ulonglong>()`（64 位 `u64`）。POSIX 规定描述符与标志命令的第三个可变参数为 `int`（32 位 `c_int`），文件锁命令为 `struct flock *`。以更宽的 `u64` 读取 C 调用方传入的 `int` 属于未定义行为，且可能读入高 32 位脏数据。此前手写的 `unistd/dup` 经 `unistd::dup` 直接调用 `Sys::fcntl`，未走 C 可变参数入口，因此首次由 `c2rust` 试点暴露。

**最小复现**

在聚合仓库中按上文命令在 KMiri 下运行：

```rust,ignore
unsafe extern "C" fn fcntl_like(_fd: i32, mut args: ...) -> u64 {
    unsafe { args.next_arg::<u64>() }
}

fn main() {
    unsafe { fcntl_like(4, 0i32) };
}
```

实测立即报出同类 `va_arg type mismatch: requested u64 is incompatible with next argument of type i32` 错误；将读取类型改为 `i32` 后正常退出。

**修复与复测**

`relibc` 独立提交 `c6e1d694` 改为按命令读取 POSIX 约定类型：`F_DUPFD | F_SETFD | F_SETFL | F_DUPFD_CLOEXEC` 调用 `__valist.next_arg::<c_int>() as u32 as c_ulonglong`，`F_GETLK | F_SETLK | F_SETLKW | F_OFD_GETLK | F_OFD_SETLK | F_OFD_SETLKW` 调用 `__valist.next_arg::<*mut flock>() as usize as c_ulonglong`，其余命令保持 `0`。修复后 `relibc/fcntl/fcntl` 与 `relibc/unistd/write` 串行复测均通过两轮 L1 审计，详见 [Phase 0 适配记录](../kernel-userspace-redesign/phase0.md#r-userspace-redesign.phase0.ub08)。

## 上游同步后的回归
r[redox.upstream]

合并 `6875d39e` 后，调度器仅将允许进入用户态的任务加入运行队列。`boot` 的工作任务沿用内核入口，创建时声明可进入用户态。启动栈由空闲上下文持有。工作窃取测试曾报告三个 512 字节的浮点状态缓冲区泄漏。提交 `24535021` 让测试中的 AlignedBox 通过 System 成对申请和释放，保留内核分配器和泄漏检查。单核启动和 12 步用户脚本也已通过定向复测。

## 移植审计
r[redox.audit]

在聚合仓库执行 `python3 tool/port-neutral.py --kernel redox` 和
`python3 tool/port-audit.py --kernel redox`。系统调用寄存器转换已移入各架构模块，
公共层只保留 Redox 空闲页表访问器 `empty_cr3` 的名称例外。后者从 GitHub 上游内核合并基点
`6875d39e` 统计，因此也包括本轮之前的 RMM 示例改动。审计检查源码边界，
无法证明原生硬件运行等价。

[acid]: https://github.com/redox-os/acid/blob/7bac8bcf0f4022f5de4b9ab0cd6dcd306d464f2e/src/main.rs
[config]: https://github.com/KMiri-rs/redox-os/blob/f3d93d17f7bb3ea4d7a944d4f74c4918d46fa268/config/auto-test.toml
[manifest]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/tests/Makefile.kmiri.mk
[metadata]: https://github.com/KMiri-rs/Redox/blob/a91869e2d487528a5b8be21a6845c4d58d9c9cd4/syscall/src/data.rs#L180-L226
[pthread]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/src/header/bits_pthread/mod.rs
[recipe]: https://github.com/KMiri-rs/redox-os/blob/f3d93d17f7bb3ea4d7a944d4f74c4918d46fa268/recipes/tests/os-test-bins/recipe.toml
[runner]: https://github.com/KMiri-rs/redox-os/blob/c531f3fbc948224e780003f8ece2e2ac15589a83/scripts/kmiri-case.py
[setup]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/kmiri/prepare.py
[sortix]: https://gitlab.com/sortix/os-test/-/tree/a9a7b87cc1f3b24e4f42c724ee1bb7f686157134
[std-fs]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/redox-rt/src/sys.rs#L861-L870

[fork-run]: https://github.com/KMiri-rs/Redox/blob/f764f5fdd5ebcf898df6bd54bf5a7d95d09e5b75/kmiri.sh#L40-L74
[thread-manifest]: https://github.com/KMiri-rs/relibc/blob/b55a77cca1d23339e4a846a4680aff808024d28a/tests/Makefile.kmiri.mk
