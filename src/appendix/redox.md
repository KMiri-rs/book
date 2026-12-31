# Redox 的 KMiri 适配

各阶段的仓库分工、依赖和验收条件见 [Redox 适配路线图](redox-roadmap.md)。

内核从 Redox `f01a561d` 切出 `kmiri-kernel`。已验证 x86-64 单核和双核、AArch64 单核，使用
`nightly-2026-11-16` 和仓库内 KMiri。若工具链尚未安装 fork，在聚合仓库执行
`(cd kmiri && ./miri install)`。构建脚本需要 NASM。

## 定向回归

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

运行原始 relibc 的 `unistd/ftruncate` 首次暴露 **1 处[运行时 UB](#redox-ub-05)**，根因位于内核仓库的共享 syscall 库。编译 relibc 原始 Rust 实现时另发现 **1 处[常量求值 UB](#redox-ub-04)**。
常量求值错误在测试启动前就阻止了编译，因此只计入适配阶段统计，不归到某个系统测试名下。

### 经过 Redox 内核的系统测试

`redox-os/config/auto-test.toml` 列出三个套件。按下表口径，**2,536 项运行时候选中，已有 10 个 Rust 等价场景在 KMiri 下跑通，原始程序跑通 0 项**。
这十个场景均经过 Redox 内核启动、调度、系统调用和任务退出。每个场景重复运行两轮只计一次。

| 测试套件 | 清单总数 | 编译与命名空间检查 | 运行时候选 | 原件跑通 | 等价跑通 | 等价数 / 清单总数 | 等价数 / 运行时候选 | 新增 UB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| ACID | 49 | 0 | 49 | 0 | 1 | 2.041% | 2.041% | 0 |
| relibc-tests | 316 | 0 | 316 | 0 | 8 | 2.532% | 2.532% | 1 |
| Sortix os-test | 6,088 | 3,917 | 2,171 | 0 | 1 | 0.016% | 0.046% | 0 |
| **合计** | **6,453** | **3,917** | **2,536** | **0** | **10** | **0.155%** | **0.394%** | **1** |

其中 relibc 的 8 个等价场景已有 **5 个**通过[原始 Rust 库实现](#redox-original-libc)运行两轮，分别是 `unistd/write`、`fcntl/create`、`time/gettimeofday`、`unistd/ftruncate` 和 `unistd/fsync`。这五项沿用 Rust 翻译入口，仍计在原来的 8 项内。上游 C 原件和测试等价性审计另计。

“运行时候选”按测试入口分类，尚未逐项确认是否触发系统调用。两个百分比衡量等价场景覆盖面，不能用作原始套件通过率。
UB 只统计实际跑通这些场景时首次暴露的独立根因。

| 套件 | 已跑通的等价场景 ID（相对套件名） | 主要判据 |
| --- | --- | --- |
| ACID | `efault` | 非法写缓冲区返回 EFAULT |
| relibc-tests | `unistd/write`、`unistd/pipe` | 输出字节、管道描述符继承与 EOF |
| relibc-tests | `unistd/dup` | 描述符共享偏移、关闭原描述符后继续读取、重定向写入 |
| relibc-tests | `fcntl/create` | 创建文件、写入 13 字节、重开后核对内容和 EOF |
| relibc-tests | `unistd/fsync`、`unistd/ftruncate` | 在线 RedoxFS 同步、重开读回、扩展到 100 字节和只读拒绝 |
| relibc-tests | `time/gettimeofday`、`sys_mman/mmap` | 时间换算、解除中间页映射后相邻页保持可用 |
| Sortix os-test | `basic/time/clock_gettime` | 单调时钟调用成功，秒和纳秒字段合法 |

**清单来源与去重规则**

- [ACID 7bac8bcf](https://github.com/redox-os/acid/blob/7bac8bcf0f4022f5de4b9ab0cd6dcd306d464f2e/src/main.rs) 按 x86-64 Redox 下 `tests.insert` 注册的不同名称计数。组合入口按一个名称计，另有 10 个 `benches` 入口。源码配方的 `cargo test` 使用另一份清单，未并入 49 项。
- 在 `Redox/relibc/tests` 运行 `make -f Makefile.kmiri.mk`，默认配置有 324 个二进制路径（208 项比对输出、116 项只查退出状态）。按 `source` 去重后得到 316 个程序，分类见下表。纯静态配置与默认配置重叠。
- [Sortix os-test a9a7b87c](https://gitlab.com/sortix/os-test/-/tree/a9a7b87cc1f3b24e4f42c724ee1bb7f686157134) 按 `misc/suites.list` 中 15 个目录和 `misc/GNUmakefile.shared` 的规则清点。扣除 `include` 的 3,758 项编译检查和 `namespace` 的 159 项命名空间检查，剩余 2,171 项。Redox 的 `recipes/tests/os-test-bins/recipe.toml` 跳过其中 5 项可能挂起的测试，表中保留这些候选。按该跳过策略，Sortix 剩 2,166 项，三个套件共 2,531 项。
- ACID 和 Sortix 采用 `Redox/redox-os/scripts/kmiri-case.py` 记录的上游版本。运行器使用 `acid/`、`relibc/` 和 `os-test/` 前缀选择场景。下表中的八个 relibc 等价场景已经计入上表。

### 子模块自身的测例

Cookbook 的 15 项是宿主构建工具单测，与上述十个系统测试场景分开统计。UB 列的 0 仅覆盖已运行部分，未执行的类别用“—”表示。

| 子模块 | 测例类别 | 测例数量 | 已适配 | 新增 UB | 判据或限制 |
| --- | --- | ---: | ---: | ---: | --- |
| redox-os | Cookbook 宿主工具单测 | 15 | 0 | — | 配置 6、配方 7、构建和文件操作各 1 |
| relibc | Rust 单元测试 | 64 | 0 | — | I/O 44、Redox exec 13、C 向量 3、网络查询 3、时间解析 1 |
| relibc | C 程序，核对标准输出 | 200 | 原件 0，等价 6 | 1 | `unistd/dup`、`unistd/write`、`unistd/pipe`、`unistd/fsync`、`unistd/ftruncate`、`fcntl/create`（后三项上游期望标准输出为空） |
| relibc | C 程序，仅检查退出状态 | 116 | 原件 0，等价 2 | 0 | `time/gettimeofday`、`sys_mman/mmap` |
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

## 用户态回归

以下 12 步仅适用于固定事件脚本。由 Rust 用户程序主动发起系统调用的路径见[执行模式](#redox-original-libc)和 [write 实例](#redox-write)。

`user` 在临时目录组合机器描述和一页引导数据，退出时清理。页首写入 Redox，
偏移 0x1a 存放入口 0x1040。由原生 `startup::kmain` 建立上下文和全局 scheme，
`userspace_init` 调用 `usermode_bootstrap` 分配引导页、装入能力表并设置只读权限。
机器没有 ACPI 表，ACPI、MADT 和 NUMA 的缺省提示符合这个配置。

返回用户态时由 `kern_miri_user_step` 读取 kmiri-user.toml。脚本提供用户事件，
没有执行 x86 机器码。系统调用经原生 `__inner_syscall_instruction` 分派。
碰到缺页时，复制原语提供已完成长度和故障信息，内核的 `page_fault_handler`
决定重试或返回 EFAULT。

| 步骤 | 判据 |
| --- | --- |
| 0–2 | 引导页 0x1000 有预期字节。clock_gettime 写入 0x1100 返回 0，写入未映射的 0x2000 返回 −14 |
| 3–4 | 读取 0x7fffffffc000 的能力计数，x86-64 为 10，AArch64 为 11，尝试写入同一只读页返回 −14 |
| 5–8 | 从 debug 根能力打开 fd 3，用户缓冲区写入 17 字节，控制台实际显示 Redox console OK，关闭返回 0 |
| 9–10 | 将 O_NONBLOCK 打包到长度参数，openat_into2 返回 fd 4，关闭返回 0 |
| 11 | 未定义的调用号 65535 经过分派返回 ENOSYS，验证后关机 |

该入口用于固定脚本回归。没有用户进程退出、完整发行版启动或任意可执行文件支持。

### 双核与设备

`./kmiri.sh smp` 独立启动两个 CPU，验证各自的页表根和空闲上下文。CPU 0 通过远端队列唤醒 CPU 1 的任务，再检查 IPI 和 TLB 应答。块设备的中断和 DMA 由[单独的板级测试](#块设备)覆盖。此处没有启动发行版用户态驱动，也未验证用户态中断。

## 适配期间的未定义行为

从 Redox 分支起点 `f01a561d` 起，共记录 **5 处独立 UB**。其中 4 处由 KMiri 在运行时发现，1 处由 rustc 在编译 relibc 的常量求值阶段发现。
按首次暴露的独立根因计数，同一宏的多次展开和同一问题的重复运行都只计一次。

| 首次暴露阶段 | UB 数量 | 案例与修复位置 |
| --- | ---: | --- |
| 前期单元测试 | 1 | [01 工作窃取夹具](#redox-ub-01) · `bf4a35ed` |
| 前期单核启动 | 2 | [02 SRAT 初始化](#redox-ub-02) · `658c581b`， [03 任务入口](#redox-ub-03) · `f80b5c0e` |
| 路线图 0、1、2A（系统调用对照）、2B、3、4、5 | 各 0 | [逐阶段统计与验证范围](redox-roadmap.md#阶段验收范围) |
| 2A 扩展：编译 relibc 原始实现 | 1 | [04 pthread 布局检查](#redox-ub-04) · relibc `e33efe2c` |
| 2A 扩展：运行原始 relibc | 1 | [05 文件调用元数据对齐](#redox-ub-05) · Redox `54bcd759` |
| **合计** | **5** | 运行时 4 处，编译期 1 处 |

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

<a id="redox-ub-01"></a>

### 01 工作窃取夹具发布的 CPU 指针失效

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

<a id="redox-ub-02"></a>

### 02 从共享 CPU 切片派生相邻可写区域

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

<a id="redox-ub-03"></a>

### 03 初始栈的任务入口丢失函数指针来源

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

<a id="redox-ub-04"></a>

### 04 relibc 的 pthread 布局检查读取未初始化字节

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

`relibc/src/header/bits_pthread/mod.rs` 中的宏改用常量断言，分别比较两种类型的 `size_of` 和 `align_of`。启用 `check_against_libc_crate` 时，对 libc 类型也做相同检查。这样保留了编译期布局检查，整个过程无需构造联合体值或读取其存储。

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

原先被阻塞的 [KMiri 原始库路径](#redox-original-libc) 也已完成编译，`unistd/write` 和 `fcntl/create` 分别运行两轮并正常退出。

<a id="redox-ub-05"></a>

### 05 ftruncate 将未对齐的文件调用元数据借用为 u64 切片

**原始诊断**

用户任务在 `unistd::ftruncate(fd, 100)` 中途停止。调用经过 relibc 的 Redox 平台实现和 `redox_rt::sys::std_fs_call_wo`，在 `StdFsCallMeta::deref` 构造切片时触发了 KMiri 的对齐检查。

<details><summary>展开完整原始诊断</summary>

```text
{{#include redox-ub/05.txt}}
```

</details>

**原因**

诊断中的 `relibc/syscall/src/data.rs` 是临时构建目录里的副本。`relibc/kmiri/prepare.py` 从 Redox 内核仓库的 `syscall/src` 复制源码。原有 `#[repr(C, packed)]` 只保证结构体按 1 字节对齐。即使两个参数的相对偏移都是 8 的倍数，结构体起始地址仍可能未对齐。把它转换为指针后调用 `slice::from_raw_parts` 构造 `&[u64]` 时就要求地址满足目标平台的对齐要求。可变切片有相同的约束。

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

Redox 提交 `54bcd759` 将 `StdFsCallMeta` 改为 `#[repr(C)]`。已有的 7 个保留字节填满首个字，编译期断言检查结构体对齐与 `u64` 相同、总长 24 字节、两个参数偏移为 8 和 16。传输布局保持不变。

按下方[原始库命令](#redox-original-libc)串行复测。两个结果文件中 `Redox/syscall/src/data.rs` 的 SHA-256 均与修复提交一致。`ftruncate` 和 `fsync` 各通过两轮 L1 检查，每轮回收后均为 277 帧。两者共用文件调用元数据，只统计一处根因。

## 上游同步后的回归

合并 `6875d39e` 后，调度器仅将允许进入用户态的任务加入运行队列。`boot` 的工作任务沿用内核入口，创建时声明可进入用户态。启动栈由空闲上下文持有。工作窃取测试曾报告三个 512 字节的浮点状态缓冲区泄漏。提交 `24535021` 让测试中的 AlignedBox 通过 System 成对申请和释放，保留内核分配器和泄漏检查。单核启动和 12 步用户脚本也已通过定向复测。

## Rust 用户程序

从聚合仓库进入 Redox 执行 `./kmiri.sh program`。临时 Cargo 清单加载 `user-programs/redox/console.rs` 和 `kmiri-user`，独立内核的构建依赖保持不变。引导页与脚本共用，但系统调用由 Rust 程序根据返回结果发起。程序读取元数据中的能力编号和描述符，使用打开操作返回的 fd 1 写入 13 字节。输出与 relibc 的 `tests/expected/unistd/write.stdout` 一致，关闭后写入返回 EBADF。时间写入未映射页、只读页及横跨 0x1ff8 的缓冲区均返回 EFAULT。能力计数保持不变，跨页复制在前一页留下了已写入的前缀。

65535 是测试结束信号。分派器返回 ENOSYS 后，适配层调用原生 `exit_this_context`。BSP 回到空闲上下文，检查任务已正常终止、不在运行且已脱离地址空间，移除无父进程的引导任务并检查弱引用失效。再次启动同一程序，确认两次退出后占用帧数相等、唤醒列表为空，最后打印 `Redox program exit OK`。这里的观察者是 BSP，尚未执行用户态父进程的 wait。

<a id="redox-original-libc"></a>

### Rust 用户程序的执行模式

同一个测试 ID 可以走两条路径。两者都启动 Redox 内核，由内核调度 Rust 用户任务。区别在于系统调用之前执行了哪些用户态代码。

| 单项运行器参数 | 用户态调用路径 | 验证范围 |
| --- | --- | --- |
| `--libc syscall`（默认） | Rust 场景直接组织系统调用，部分复用 relibc 参数转换 | 内核分派、用户内存复制、文件或设备行为 |
| `--libc original` | Rust 翻译入口调用 relibc 的 C ABI 函数，经 Redox 平台实现和 redox-rt 发起系统调用 | 在上述路径上增加实际经过的库代码，包括返回值转换和线程局部的 `errno` |

`Redox/relibc/kmiri/prepare.py` 在临时构建目录中选择 Redox 平台代码，接入 KMiri 的运行时和系统调用传输层。
`runtime.rs` 为当前用户执行流建立线程控制块（TCB）。文件场景还从内核提供的能力初始化文件描述符表和工作目录。
目前每个测试进程使用一个 Rust 用户执行流。测试不加载上游 C 二进制，也不依赖发行版的动态加载器。
翻译规则和等价性判据见 [Redox 测试适配](redox-tests.md)。

在 `Redox` 目录下串行复现，使用包含用户态 TLS 支持的 KMiri。每项使用独立的新结果目录。

```sh
export MIRI="$(realpath ../kmiri/target/release/miri)"
out=$(mktemp -d)
python3 redox-os/scripts/kmiri-case.py relibc/unistd/write "$out/write" --libc original
python3 redox-os/scripts/kmiri-case.py relibc/fcntl/create "$out/create" --libc original
python3 redox-os/scripts/kmiri-case.py relibc/time/gettimeofday "$out/gettimeofday" --libc original
python3 redox-os/scripts/kmiri-case.py relibc/unistd/ftruncate "$out/ftruncate" --libc original
python3 redox-os/scripts/kmiri-case.py relibc/unistd/fsync "$out/fsync" --libc original
```

查看各目录的 `console.log` 和 `result.json`。运行器按两次退出划分日志，逐轮检查库入口标记、系统调用轨迹和适用的标准输出样本。
`write` 走内核 debug scheme，`create` 还要启动独立的 RedoxFS 服务，创建文件、写入、关闭、重开并核对内容和 EOF。
`gettimeofday` 在对齐修复前已通过两轮 L1 检查，每轮经过时间查询、printf 和 Redox 写入入口。
`ftruncate` 验证按描述符和路径扩展到 100 字节、短读、EOF 和只读拒绝。`fsync` 重建上游 example_dir 中的空文件，每轮检查一次同步调用和重新打开后的文件内容。
两轮执行成功只证明这些断言通过。判定与上游测试等价时，还需核对输入、前置条件和断言。

<a id="redox-write"></a>

## 示例：KMiri 如何解释执行 unistd/write

一次 `write` 在同一 KMiri 实例内跨越用户态和内核态。**用户程序和内核都执行 Rust MIR。KMiri 在系统调用处暂停用户程序，把请求交给内核，再把内核的结果送回原调用点。** 下图对应实测的 x86-64 路径。

```mermaid
sequenceDiagram
    participant U as Rust 用户测试
    participant L as relibc 与 redox-rt
    participant M as KMiri
    participant K as Redox 内核
    participant D as Debug scheme
    K->>M: kern_miri_user_step
    M->>U: 运行用户任务
    rect rgb(225, 239, 255)
        Note over U,L: 用户态
        U->>L: unistd::write(1, buf, 13)
        L->>L: Sys::write → posix_write
        L->>L: 复制 13 字节到用户地址 0x1700
        L->>M: kern_miri_u_call(SYS_WRITE, args, ret)
    end
    M->>M: 暂停用户执行流，保存返回位置
    M-->>K: user_step 返回系统调用事件
    rect rgb(222, 245, 229)
        Note over K,D: 内核态
        K->>K: dispatch_user_call → __inner_syscall_instruction
        K->>K: SYS_WRITE → sys_write，查找 fd 1
        K->>D: kwrite 读取用户缓冲区
        D-->>K: 输出 Hello World! 和换行，返回 13
    end
    K->>M: 写入返回值，再次调用 user_step
    M-->>L: 恢复原用户执行流，返回 13
    L-->>U: write 返回 13，断言通过
```

### 从用户指针到内核读缓冲区

`user-programs/redox/console.rs` 先检查新任务的 fd 1 尚未打开，再从 debug 根能力打开 fd 1。
`user-programs/redox/original.rs` 在 `with_runtime` 中执行以下测试主体。

```rust,ignore
let msg = b"Hello World!\n";
let send = || unsafe { unistd::write(1, msg.as_ptr().cast(), msg.len()) };
assert_eq!(send(), 13);
assert_eq!(kmiri_user::syscall(::syscall::SYS_CLOSE, &[1]), 0);
assert_eq!(send(), -1);
assert_eq!(relibc::platform::ERRNO.get(), ::syscall::EBADF);
```

两次 `send()` 都经过 relibc 的 `header/unistd/mod.rs`。它从指针和长度构造切片，调用 Redox 的 `Sys::write`，
再经 `calls::write` 和 `redox_rt::sys::posix_write` 进入传输层。中间的关闭操作直接发出 `SYS_CLOSE`，本例不验证 libc 的 `close`。

```mermaid
flowchart TB
    A["用户态 MIR 中的字节数组（13 字节）"]
    B["transport.rs 用 UPtr 逐字节写入"]
    C["当前任务的 Redox 用户映射 0x1700 至 0x170c"]
    D["内核构造 UserSlice::ro 并交给 sys_write"]
    E["debug scheme 从用户映射复制数据并输出"]
    A --> B --> C
    B -->|"SYS_WRITE，fd 1，地址 0x1700，长度 13"| D
    D --> E
    C -->|"用户数据"| E
```

内核收到的是映射页中的地址。原始 Rust 指针只在用户侧用于构造切片。
`Redox/relibc/kmiri/transport.rs` 为输入保留 `[0x1700, 0x2000)`，超出容量时先返回 `E2BIG`。
因此本例覆盖了库内切片构造、显式复制和内核读取，尚未验证任意用户指针直接跨越系统调用边界的行为。

### 系统调用怎样交回控制权

| 步骤 | 实现位置 | 本例中的状态变化 |
| --- | --- | --- |
| 暂停用户态 | `kmiri/src/shims/kmiri_user_flow.rs` | `user_call` 保存待返回的调用，以 `Event::Syscall` 交出调用号和六个参数 |
| 回到内核 | `Redox/src/startup/memory/kmiri/user.rs` | `kern_miri_user_step` 返回，内核从 `entry.words` 取参数并调用 `dispatch_user_call` |
| 填写寄存器现场 | `Redox/src/arch/x86_64/mod.rs` | RAX 放调用号，RDI、RSI、RDX 分别放 1、0x1700、13，调用 `__inner_syscall_instruction` |
| 处理写入 | `Redox/src/syscall/mod.rs`、`syscall/fs.rs`、`scheme/debug.rs` | 分派 `SYS_WRITE`，查描述符并调用对应 scheme 的 `kwrite` |
| 恢复用户态 | `user.rs` 和 KMiri 用户执行流 | 从 RAX 取回结果，写入 `position.values[0]`，下次 `kern_miri_user_step` 恢复原调用 |

AArch64 的 `dispatch_user_call` 使用 X8 和 X0～X5，调用 `interrupt::exception::svc`，从 X0 取回结果。
这两种适配都由解释器交接执行上下文，跳过硬件陷入和异常返回指令。本次日志只验证了 x86-64 路径。

### 对照日志检查成功与失败

下面摘录第一轮中打开 fd 1 之后的调用。十进制调用号 553648132 表示 `SYS_WRITE`，536870918 表示 `SYS_CLOSE`。

```text
[kmiri user] flow 0: syscall 553648132(0x1, 0x1700, 0xd, 0x0, 0x0, 0x0)
Hello World!
[kmiri user] flow 0: 553648132 returned 13
[kmiri user] flow 0: syscall 536870918(0x1, 0x0, 0x0, 0x0, 0x0, 0x0)
[kmiri user] flow 0: 536870918 returned 0
[kmiri user] flow 0: syscall 553648132(0x1, 0x1700, 0xd, 0x0, 0x0, 0x0)
[kmiri user] flow 0: 553648132 returned -9
```

第一次写入输出 13 字节，含末尾换行。关闭 fd 1 后，同样的参数得到内核返回值 `-9`。
传输层的 `Error::demux` 将其还原为 `EBADF`，relibc 的 `or_minus_one_errno()` 设置线程局部的 `errno`，向测试返回 `-1`。
这两个返回值分别来自系统调用边界和 libc 接口。两轮任务均正常退出，退出后占用帧数均为 277。
回归判据是两轮计数一致，277 只是本次观测值。

## 移植审计

在聚合仓库执行 `python3 tool/port-neutral.py --kernel redox` 和
`python3 tool/port-audit.py --kernel redox`。系统调用寄存器转换已移入各架构模块，
公共层只保留 Redox 空闲页表访问器 `empty_cr3` 的名称例外。后者从 GitHub 上游内核合并基点
`6875d39e` 统计，因此也包括本轮之前的 RMM 示例改动。审计检查源码边界，
无法证明原生硬件运行等价。

#### 跨地址空间的 scheme 请求

`./kmiri.sh program scheme/ipc` 将服务和客户端放在不同的 Redox 上下文中。服务端取得根描述符后发出 65534，原分派器返回 ENOSYS，测试入口再创建客户端，转交 fd 2，并在独立地址空间映射一页。客户端入口为 0x1050。它没有首进程的全局能力表。每个上下文各自调用 65535 退出。BSP 逐个检查任务状态和弱引用，最后比较两轮占用帧数。

最初给两个任务都运行完整的 usermode_bootstrap，退出时在 src/scheme/mod.rs 触发 `assertion failed: scheme.is_some()`。重复创建的管理能力都指向 ID 0，第二次关闭时该项已经被移除。现在只复用页映射步骤。这个断言来自内核，KMiri 没有报告 UB。

#### 内核与 RedoxFS 的分步重放

在 Redox 目录用下面三条命令复现同一个文件场景。前一条成功后再运行下一条，日志保存在新建的临时目录中。

```bash
logs=$(mktemp -d)
./kmiri.sh program scheme/record > "$logs/requests.log" &&
    ./redoxfs/kmiri.sh replay "$logs/requests.log" > "$logs/replies.log" &&
    ./kmiri.sh program scheme/replies "$logs/replies.log" > "$logs/client.log"
```

| 步骤 | 输入与检查 |
| --- | --- |
| 记录 | 引导两个独立的用户上下文。服务端从内核套接字读出 Sqe，在应答前复制路径或写入字节，清零地址字段。两轮共 14 条 SQE 记录。 |
| 文件服务 | 每轮使用新的 RedoxFS 内存盘，以实际分配的句柄重放七条请求。四条应答各含 16 字节 Cqe 和 5 字节输出区。仅 Read 带回数据。两轮结果一致才输出一行 REDOXFS_CQES。 |
| 应答 | 重新引导 Redox。服务端逐项核对路径、打开标志、tag、操作码、长度和偏移，通过套接字写回原始 Cqe。读请求另将五字节输出写入本轮映射。客户端独立检查系统调用结果及读回内容。 |

这是固定负载的离线协议验证。两次内核启动之间只传递数据，不共享地址空间或磁盘。服务端运行时没有挂载 RedoxFS，不能据此判断在线服务的并发处理、进程凭据查询或磁盘驱动行为。

### 在线文件服务

在 Redox 目录运行 `./kmiri.sh program scheme/live`。默认构建相邻 kmiri 仓库的 release 解释器，可用 MIRI 指定已有二进制。临时 Cargo 清单从 RedoxFS 的锁文件开始解析，离线使用本机已缓存的依赖。机器内存为 256 MiB，每个 Rust 执行流使用 8 MiB 私有栈。服务使用 8 MiB DiskMemory 和固定时间。用户缓冲区仍通过 Redox 映射传递。此场景不启动发行版、进程管理器或 FUSE，不支持需要外部凭据服务的请求。

`./kmiri.sh program scheme/live-offsets` 以不同身份启动两名读者，检查权限拒绝与独立偏移。成功时两轮共退出六个任务。这里的读写使用 relibc 平台参数转换和 kmiri-user 地址复制。

### 通过 RedoxFS 运行 relibc 文件测试

以下命令和判据对应默认的 `--libc syscall` 对照路径。原始库路径见[执行模式](#redox-original-libc)。在 `Redox` 目录串行运行所选用例，每次指定一个尚不存在的结果目录。

```sh
python3 redox-os/scripts/kmiri-case.py relibc/unistd/dup /tmp/redox-dup
python3 redox-os/scripts/kmiri-case.py relibc/fcntl/create /tmp/redox-create
python3 redox-os/scripts/kmiri-case.py relibc/unistd/fsync /tmp/redox-fsync
python3 redox-os/scripts/kmiri-case.py relibc/unistd/ftruncate /tmp/redox-ftruncate
```

其中 `fsync` 和 `ftruncate` 通过 `SYS_CALL` 传入 `STD_FS` 元数据。内核将请求转发给独立地址空间中的 RedoxFS，
服务使用原有的 `FileScheme` 和文件资源实现。每项均检查打开、操作、关闭、重开、读回和 EOF。
单项运行器将服务依赖、构建输入摘要和两轮退出结果写入 `result.json`，系统调用轨迹保存在 `console.log`。

- `dup` 通过 `SYS_DUP_INTO` 将描述符 4 复制到 5。读出 `a` 并关闭 4 后，5 接着读出 `b`。随后将重开的文件复制到空闲的描述符 1，写入 `hello fd 4`，重开验证内容。目标编号由客户端指定，未验证 relibc 自动选取空闲编号、替换已有标准输出或上游 printf 输出。
- `create` 以只写、创建、截断标志和 0755 模式打开 `create.out`，写入上游的 13 字节并关闭。额外以只读方式重开，逐字节核对内容和 EOF。
- `fsync` 在测试卷创建并写入 `sync`，以此替代上游的预置文件。以读写方式重开，同步返回 0，关闭后读回 `redox`。内存盘上的重新打开不能证明断电持久性。
- `ftruncate` 创建 `ftruncate.out`，按描述符扩展到 100 字节。关闭后按路径重新打开并再次设置长度，模拟上游的 `truncate(path, 100)`。请求读取 101 字节时只返回 100 个零字节，末尾哨兵不变。用只读描述符截断返回 EBADF。

### AArch64 引导

在 Redox 下用 `./kmiri.sh arm-boot` 检查页映射、堆和调度，用 `./kmiri.sh arm-user` 检查用户态引导与系统调用。再运行 `./kmiri.sh arm-console` 检查 Rust 控制台程序两轮退出和回收。三个入口均使用单核，和上表中的 5 项 AArch64 解析单测分开计数。原生构建可用 `cargo check --locked -Zbuild-std=core,alloc --bin kernel --target aarch64-unknown-linux-gnu` 检查。

### 块设备

`./kmiri.sh block` 只在命令行标记为 block 时执行。成功日志依次包含 `Redox block cancellation OK`、`Redox block IRQ and IOERR OK` 和 `Redox block DMA released`。磁盘由解释器初始化，测试不读写宿主块设备。

### 在线断开

`./kmiri.sh program scheme/live-disconnect` 在收到 OpenAt 后关闭套接字。查看客户端的三次返回值，依次为 −19、−9、−19。只有服务和客户端都正常退出、两轮资源计数一致时，才会显示 `Redox program exit OK`。
