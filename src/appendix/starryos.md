# StarryOS 的 KMiri 适配

StarryOS 使用 ArceOS 作为内核运行时，因此可以复用 [ArceOS 的 KMiri 板](arceos.md)。
主核完成初始化后，可以直接运行 StarryOS 内核白盒测试。要验证进程管理，还要从
根文件系统找到 `/init`，加载 ELF，创建 PID 1，再让进程通过系统调用或异常回到内核。
仅看到 `Primary CPU 0 init OK.` 还无法判断 StarryOS 的进程管理是否工作。

本文记录 TGOSKits 的 `adapt/starryos-kmiri` 分支（`bf5a14c01`）和 KMiri 的
`79754ad52`，起点是 ArceOS 适配提交 `988be0af8`。源码路径相对于 `tgoskits/`，命令在 KMiri 聚合仓库根目录执行。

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

**KMiri 支持 PID 1 系统测试和内核白盒测试。**
两条路径都依赖 ArceOS 运行时，但启动后的入口、测试输入和通过判据不同。

| 路径 | 实际入口与证据 | 当前状态 |
| --- | --- | --- |
| PID 1 系统测试 | `starryos` 二进制装载用例 ELF，核对系统调用、异常和进程终止状态 | 上述两项通过 |
| 内核白盒测试 | `starry-kernel` 的独立测试目标 `axtest_kernel` 注册内核内的测试函数，由 axtest 输出 KTAP | 第一至第六阶段分别通过 35、77、89、59、57、6 项，累计分批通过 323/323 项 |
| 宿主组件测试 | Rust 测试框架对单独模块执行断言 | 可用于定位问题，不计入整核结果 |

### axtest_kernel 测什么

`axtest_kernel` 是 `os/StarryOS/kernel/Cargo.toml` 中声明的独立测试目标。
同一个镜像可以收集多个内核模块里的 `#[axtest::axtest]` 函数，直接调用内部接口，
检查分配审计、线程生命周期、块设备运行时和 vsock 事件等行为。它使用
`#![no_std]`、`#![no_main]` 和 `harness = false`。Cargo 负责编译和启动，
断言在目标内核的任务上下文中执行。这个入口不装载用户 ELF，也不创建 PID 1。

从聚合仓库根目录执行以下命令。第一条只做类型检查，第二条启动一次内核运行分配审计。

```sh
make -C kmiri starryos TEST=check-axtest
make -C kmiri starryos TEST=axtest-alloc
```

分配审计的两项单核测试都来自 `os/StarryOS/kernel/src/alloc_audit_axtest.rs`，直接用
`Box::new` 和 `drop` 触发内核分配与释放。表中计数由原测试函数断言。

| 测试函数 | 验证内容 | KMiri 结果 |
| --- | --- | --- |
| `nested_scope_keeps_the_outer_count` | 外层分配一次后进入内层，内层计数为 0，外层仍为 1 | 通过 |
| `deallocations_are_counted_separately_from_allocations` | 作用域内分配并释放时计数为 1/1，持有到作用域结束时为 1/0 | 通过 |
| `scope_ending_on_one_cpu_keeps_counting_on_another` | 一个 CPU 结束审计时，另一 CPU 继续计数 | 第六阶段双核通过，单核上会直接返回 |

### 从内核启动到 KTAP 报告

1. `os/StarryOS/kmiri/run.sh` 使用 `cargo miri test -p starry-kernel --test axtest_kernel`，
   指定 RISC-V 裸机目标，启用 `axtest` 特性和 `--cfg axtest`。
   测试目标携带 `cfg(test)`，通过 `include!("root.rs")` 编入内核和模块内测试，
   同时避免在库中重复生成内核符号。特性还打开了分配审计和故障注入支持。
2. `miri_start` 经 ArceOS 的 KMiri 板进入 `ax_runtime::rust_main`。内核初始化
   buddy-slab 分配器、地址空间、调度和中断，解包 newc 归档，默认建立内存根，块测试选择 ext4 根。
   KMiri 为内核映像结束地址 `_ekernel` 提供布局符号，供模块代码取址。
3. 原生入口由 `#[axtest::tests]` 生成。KMiri 的测试入口调用同一个
   `init_kernel_test_services`，初始化 cgroup、stop_machine、陷阱处理和 epoll
   通知线程，再调用原 axtest 执行器。板级配置收集 `.axtest_array` 测试描述符
   和 `.axtest_mod_hooks` 模块钩子。内核从引导参数 `axtest=<组名>[:<函数名>]`
   读取选择条件，用编入镜像的 `os/StarryOS/kmiri/axtest-cases.txt` 生成精确名单。
   执行器的 `with_cases` 按完整模块路径与函数名筛选，KTAP 计划与实际调度共用这份名单。
4. 内核检查选中数和通过数后关机。运行器要求退出码为 0，并核对启动顺序、
   KTAP 计划、每条具名通过记录和汇总。空跑、漏跑、重复、跳过或 panic 都会失败。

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

原生 RISC-V 与 KMiri 配置均通过了该目标的类型检查。第六阶段验证了双核交错执行，未采集代码覆盖率。

## axtest_kernel 的适配进度与优先级

**323 项均已在 KMiri 分批通过（100%）。前五阶段在单核上通过 317 项，第六阶段在双核上通过 6 项。**
上面的 KTAP 计划 `1..2` 只统计筛选后的用例。两个 PID 1 系统用例另计。

统计基于 TGOSKits `bf5a14c01` 的 `riscv64gc-unknown-none-elf` 目标，启用
`axtest` 特性和 `cfg(axtest)`。分别对原生和 KMiri 配置做 Rust 宏展开，
按完整模块路径和函数名核对 `.axtest_array` 中的描述符。两份名单完全相同，
共涉及 15 个顶层模块、75 个直接注册测试的模块。切换架构或特性后需重新统计。

### 各阶段适配汇总

| 适配阶段 | 测试模块 | 测试数量 | 适配数量 | 适配比例 | UB 数量 | 未适配原因 |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| 第一阶段 | 分配审计、VMA、页面索引、内存对象、地址选择、页帧管理 | 35 | 35 | 100% | 1 | — |
| 第二阶段 | 写时复制、共享映射、文件描述符、管道 | 77 | 77 | 100% | 2 | — |
| 第三阶段 | 地址空间、进程、线程、系统调用 | 89 | 89 | 100% | 1 | — |
| 第四阶段 | futex、epoll、定时器、伪文件系统 | 59 | 59 | 100% | 1 | — |
| 第五阶段 | 内存访问与映射、换页、DRM、eBPF、perf、内核钩子、块设备、ext4 重新挂载 | 57 | 57 | 100% | 4 | — |
| 第六阶段 | 跨核分配审计、地址空间快照、空闲 CPU、perf 组事件、内核文本修补 | 6 | 6 | 100% | 2 | — |
| **合计** | **15 个顶层模块** | **323** | **323** | **100%** | **11** | **—** |

每项测试只计一次，实际执行目标断言并通过才计入适配数量。第三阶段最初尝试的 92 项中，
可写 ext4 重新挂载归入第五阶段，另外 2 项跨核用例归入第六阶段。
第六阶段还包括第一阶段推迟的跨核审计和第五阶段推迟的 2 项 perf、1 项文本修补。

UB 按首次暴露问题的阶段和独立根因计数，包含接入分配审计时的打印回调问题、
适配代码和测试夹具中的 UB。启动及 PID 1 路径的 3 处 UB、组件单测发现的 1 处
空注册表 UB 另计，详见[适配期间的未定义行为](#适配期间的未定义行为)。

### 第一阶段的运行方法与结果

第一阶段在已有 2 项分配审计上增加 33 项。VMA、页面索引、页面对象和地址选择
共 31 项，另外两项检查页帧清零对相邻页面的影响，以及线性映射在槽位回收前
能否保留提供者。以下命令分别演示按组运行、按函数复现和选择整个第一阶段。

```sh
make -C kmiri starryos TEST=axtest-objects
make -C kmiri starryos TEST=axtest-vma CASE=ordered_iteration_does_not_retain_unvisited_snapshots
make -C kmiri starryos TEST=axtest-phase1
```

| TEST | 选中数 | 原始断言关注点 |
| --- | ---: | --- |
| `axtest-alloc` | 2 | 分配审计嵌套与释放计数 |
| `axtest-vma-edit` | 5 | 路径复制、快照引用、计数与片段合并 |
| `axtest-vma-range` | 6 | 范围查询、局部锁定、权限和大页策略 |
| `axtest-vma-search` | 2 | 跳过空隙不足的子树，限制查找访问的节点 |
| `axtest-vma-stress` | 2 | 2,000 次变更尝试与多组对齐、长度和提示地址下的首次适配搜索 |
| `axtest-index` | 5 | COW 索引 3 项，共享页面索引 2 项 |
| `axtest-objects` | 8 | 反向映射、延迟释放、故障回滚与子页所有权 |
| `axtest-placement` | 3 | 提示地址可用、搜索回退与空间耗尽 |
| `axtest-frames` | 2 | 页帧清零和线性映射 |
| **合计** | **35** | 同一函数只计一次 |

**上述 35 项全部通过，无失败或跳过。** 本次按组启动，两个压力用例用 `CASE` 分开运行。
核对 10 份启动日志后，按完整模块路径与函数名去重，结果与名单逐项一致。
本次未验证 `axtest-phase1` 在同一次启动中顺序运行全部 35 项的结果。

`axtest-vma` 合并上述四个 VMA 分组。指定 `CASE` 时必须匹配组内唯一的完整函数名。
启动前运行器检查选择是否有效，关机后逐项比对内核实际报告的模块和函数名。
单项日志保存在 `tgoskits/target/kmiri-starry/<TEST>-<CASE>.log`。
VMA 压力测试保留了原循环次数，COW 索引测试在逐个插入 1,024 个所有者时反复
校验树结构。长测可以通过 `KMIRI_TIMEOUT` 设置超时秒数。

### 长循环暴露的两个解释器问题

第一阶段新增的 33 项测试中，**没有发现新的内核未定义行为（UB）**。
此前接入分配审计时发现的打印回调指针来源丢失问题，见文末的未定义行为表。
这次长循环暴露了两处 KMiri 资源管理问题，排查时首先要区分资源属于哪一层。

| 现象 | 消耗的资源 | 定位依据 | KMiri 修复 |
| --- | --- | --- | --- |
| 解释器常驻内存随循环增长 | 宿主机内存 | 不可达借用标签的诊断记录仍被保留 | `a99866b52` |
| 内核释放对象时报告地址耗尽 | 模拟内核映像的静态地址空间 | 同一源码位置重复占用静态地址 | `79754ad52` |

#### 借用标签的诊断历史为何持续增长

VMA 和页面索引测试会反复借用长期存活的对象。为了在交互式调试器中展示借用关系，
KMiri 会记录标签的创建、失效和保护事件，以及相应的函数名与源码位置。
原实现在普通运行时也为每个新标签格式化函数名。即使来源信息垃圾回收（GC）
已从借用栈清除不可达标签，分配对象的诊断历史仍保留相应事件。
在 VMA 编辑组运行期间，单个解释器进程的常驻内存曾超过 5 GiB。

修复后，KMiri 在启动时决定是否保留调试器所需的完整历史。
普通运行省去调试界面专用的函数名格式化，并在 GC 时调用
`AllocHistory::retain` 清理不可达标签的事件。交互式调试仍能追溯标签的祖先。
在修复后的 VMA 压力用例中，观测到单个进程常驻内存约为 1.2～1.5 GiB。
这些数据来自不同用例的运行采样，不能用来计算同一负载下的降幅。

**如何确认借用检查仍然有效？** 使用 `-Zmiri-provenance-gc=1` 让解释器每个基本块
都执行一次 GC，分别检查以下两个 KMiri 回归用例。

- `tests/pass/protector-gc.rs` 正常退出，覆盖弱保护指针对应的分配已被释放的情况。
- `tests/fail/stacked_borrows/fnentry_invalidation.rs` 如期报告非法读取，
  并指出借用标签的创建位置和导致它失效的函数调用。这个预期错误来自解释器反例。

#### 为什么释放堆对象时会耗尽静态地址空间

从聚合仓库根目录单独运行触发问题的 VMA 合并测试。

```sh
make -C kmiri starryos TEST=axtest-vma CASE=every_mutation_leaves_no_mergeable_neighbours
```

修复前，解释器在 `GlobalAllocator::dealloc` 获取 IRQ 锁时停止。
完整调用栈保存在 KMiri 提交 `79754ad52` 中，诊断开头如下。

```text
error: resource exhaustion: there are no more free addresses in the address space
--> memory/ax-alloc/src/buddy_slab.rs:251:24
```

报错行执行的是 `self.heap_gate.lock_irqsave()`。这条调用路径使用
`#[track_caller]` 获取调用位置。跟踪地址分配发现，rustc 反复求值
`Location::caller()` 时，会为同一个调用点生成内容相同、分配标识不同的只读常量。
在该 RISC-V 目标上，每份常量占 24 字节。KMiri 按新标识逐次分配永久地址，
加上对齐和随机间隔，最终填满约 4 MiB 的静态数据区。释放内核堆对象只能归还堆空间。

修复限定在使用 KMiri 配置并求值 `caller_location` 的路径。
KMiri 先用 rustc 的 `reserve_and_set_memory_dedup` 复用内容相同的只读常量，
再分配地址和根标签，保留指针偏移、不可变性与共享引用信息。
可写对象和其他匿名常量沿用原有分配策略。

回归用例 `tests/pass/kmiri/caller-location-in-loop.rs` 在旧版上无法通过地址复用断言。
修复后，同一调用点循环 128 次复用地址，另一调用点仍返回不同的行号和正确的文件名。
地址复用是该 KMiri 实现的行为，Rust 程序不能普遍依赖这一点。
原 VMA 用例也完成了全部 2,000 次变更尝试，报告
`AXTEST_SUMMARY pass=1 fail=0 skip=0 total=1`。

### 第二阶段的运行方法与结果

第二阶段覆盖写时复制（COW）34 项、共享映射 7 项、文件描述符 16 项和管道 20 项。
这四个模块直接注册的 **77 项全部分批通过，失败和跳过均为 0**。
第一阶段的 5 项页面索引测试在子模块中注册，未重复计入。

| TEST | 通过数 | 主要检查 |
| --- | ---: | --- |
| `axtest-cow-fault` | 9 | 零页共享、私有文件缺页、克隆失败与过期缺页请求 |
| `axtest-cow-rollback` | 11 | 稀疏映射、权限修改、填充和未发布变更的回滚 |
| `axtest-cow-move` | 2 | 移动映射与恢复源、目标区间 |
| `axtest-cow-huge-map` | 5 | 透明大页创建、分配回退、移动子页 |
| `axtest-cow-huge-split` | 4 | 局部修改权限和解除映射时的拆分与回滚 |
| `axtest-cow-huge-write` | 3 | 独占子页复用、分叉后按需复制、丢弃后重新缺页 |
| `axtest-shared` | 7 | 多个映射共享页面及局部解除映射 |
| `axtest-fd` | 16 | 描述符预留、表私有化、最后一个所有者关闭与 exec 失败 |
| `axtest-pipe-io` | 7 | 读写、容量、页边界和轮询唤醒 |
| `axtest-pipe-wait` | 7 | 独占唤醒顺序、锁竞争和等待登记 |
| `axtest-pipe-reopen` | 6 | 端点重新打开、对端关闭和错误返回 |

各组独立启动内核，其中 `axtest-cow-huge-write` 的 3 项分别用 `CASE` 单独启动并核验。
下面两条命令分别运行一组测试和一个指定函数。

```sh
make -C kmiri starryos TEST=axtest-pipe-wait
make -C kmiri starryos TEST=axtest-fd CASE=exec_snapshot_failure_is_fatal_instead_of_a_recoverable_success
```

名单按阶段、分组、模块路径和函数名记录。分组可以按连字符边界合并，
例如 `axtest-cow-huge` 选择 12 项，`axtest-cow` 选择 34 项，`axtest-pipe` 选择 20 项。
`axtest-phase2` 选择全部 77 项。本次未验证在一次启动内连续运行这 77 项。
大页用例由内核直接操作映射和页表，覆盖范围不包括用户指令访问非恒等映射。

**文件描述符测试需要可装载的 ELF。** 执行上面的单项时，运行器把
`pid1-exit-thread` 的静态 ELF 打包到 `/sbin/init`，让原测试经文件系统找到候选程序。
测试调用 `do_execve`，注入描述符表快照分配失败，在系统调用边界检查
`ENOMEM`、待处理的 SIGKILL 或 SIGSEGV、原表身份和关闭次数。无需进入用户态。

**调度与回收也在测试范围内。** 两处 UB 的修复见文末。文件描述符组还暴露了
一处独立的调试断言错误（`3ab4f531f`）。RISC-V 上，内核线程可以没有用户地址空间句柄，
同时 CPU 仍保留上一个用户地址空间。切回同一地址空间时，内核现在检查延迟借用标志，
并继续核对租约和 CPU 活跃位。

### 第三阶段的运行方法与结果

从地址空间、进程、线程和系统调用中选出 92 项新增候选。**89 项分组通过，3 项在前置条件处失败。**
单核名单只收录前者。第一阶段已经运行的 3 项 `syscall::mm::placement` 不重复计数。
`task::futex`、`syscall::sync::futex` 和定时器留到第四阶段。

| TEST | 通过数 | 核心断言 |
| --- | ---: | --- |
| `axtest-aspace` | 9 | 映射发布、等待 TLB 确认、缺页重试和回滚 |
| `axtest-lifecycle-active` | 6 | 激活位图、根切换、退出期间的租约和回收许可 |
| `axtest-lifecycle-fault` | 4 | 持有地址空间引用时处理缺页、重试与写入前填充 |
| `axtest-lifecycle-reclaim` | 7 | 内存压力、工作集保护、延迟释放和最后一个所有者退出 |
| `axtest-lifecycle-tag` | 4 | 地址空间标签容量、代际切换、耗尽与刷新回退 |
| `axtest-process-id` | 10 | PID 身份、退出、僵尸进程和回收 |
| `axtest-process-topology` | 10 | 进程组、会话、父子关系和孤儿进程接管 |
| `axtest-process-state` | 8 | 记账、cgroup、内存所有权、资源限制和 ptrace |
| `axtest-thread-sched` | 10 | 调度锁、中断状态、健壮锁所有者退出和分配失败 |
| `axtest-thread-switch` | 3 | 用户上下文创建失败回滚与四种地址空间切换 |
| `axtest-syscall-fs` | 5 | 管道容量、重开权限、pidfd 和文件写入权限 |
| `axtest-syscall-mount` | 6 | 挂载关系变化、卸载和延迟分离 |
| `axtest-syscall-task` | 7 | clone 发布、创建失败回滚与 wait 状态 |

每行独立启动一次内核，核对 KTAP 计划、具名记录、汇总、关机和解释器退出码。
13 组最终日志中均无失败或跳过。可以按组、按函数或按阶段选择测试。
`axtest-phase3` 的选择结果已核对，未在一次启动中连续执行全部 89 项。

```sh
make -C kmiri starryos TEST=axtest-lifecycle-reclaim
make -C kmiri starryos TEST=axtest-thread-sched CASE=robust_owner_death_preserves_concurrent_waiters
make -C kmiri starryos TEST=axtest-phase3
```

**单核上的地址空间租约。** 5 项测试原先固定在 CPU 2 的位上申请租约，单核会先返回
`InvalidCpu`。这些测试由当前线程控制租约的获取和释放，检查位图、TLB 义务和回收状态。
测试现在选择 `min(2, cpu_num - 1)`，按相同编号核对完整位图（`c0008d363`）。
在四核目标上仍使用 CPU 2。单核结果不覆盖远程 IPI 和硬件 TLB 刷新。

**内核访问用户同步字。** RISC-V 的原始 nofault 入口依赖汇编。KMiri 在
`components/axcpu/src/arch/riscv64/uspace/kmiri.rs` 中复用当前 Sv39 根，
在单核关中断期间检查用户位和读写权限，对翻译后的物理页执行对齐的 32 位操作
（`2d717cf90`）。比较不相等时只需读取，相等时再验证写权限并原子复核。
健壮锁测试验证了等待者标志、比较成功与失败、只读和未映射页返回
`Fault`，以及零页保持不变。该路径不补页，也未验证跨页复制或多核争用。

下列三项在第三阶段尝试运行时受阻。第五阶段已补齐可写 ext4 根，第六阶段已在双核上通过前两项。

| 用例 | 实际阻塞原因 |
| --- | --- |
| `memory_owner_replacement_preserves_pinned_snapshot` | 读取者要固定在 CPU 1，写入者在 CPU 0 同时发布新所有者。单核时辅助函数返回 false |
| `idle_cpu_cycle_rejection_retains_active_mm` | 原断言要求多核，随后需要 CPU 1 保留地址空间并参与下线尝试 |
| `writable_remount_preserves_concurrent_file_admission` | 原断言要求可写 ext4 根，当时使用 ramfs，第五阶段已通过 |

### 第四阶段的运行方法与结果

**59 项分批通过，失败和跳过均为 0。**
其中 24 项属于 futex（含 1 项系统调用测试），7 项属于 epoll，15 项属于定时器
（含 1 项 timerfd），13 项属于伪文件系统。计数以模块路径和函数名为准。

| TEST | 通过数 | 核心断言 |
| --- | ---: | --- |
| `axtest-futex-core` | 10 | 唤醒计数、共享键、无故障访问失败和等待者登记回滚 |
| `axtest-futex-repark` | 10 | 重新阻塞前的中断、唤醒、队列锁竞争与重排 |
| `axtest-futex-deadline` | 3 | 等待队列、单调时钟和实时时钟下的超时与唤醒仲裁 |
| `axtest-futex-syscall` | 1 | 唤醒完成由调度器推进 |
| `axtest-epoll` | 7 | 嵌套监听、锁外释放最后一个引用和延迟唤醒 |
| `axtest-timer-interval` | 7 | 实时任务时间阈值、进程 CPU 计时和闹钟代次 |
| `axtest-timer-posix` | 7 | 时钟采样、到期批次、目标退出和过期信号 |
| `axtest-timer-fd` | 1 | timerfd 析构时注销时钟变化监听 |
| `axtest-pseudofs-proc` | 6 | 目录分批读取、重复名称、diskstats 和 mountinfo 格式 |
| `axtest-pseudofs-dev` | 5 | 软件栅栏信号、设备移除唤醒、输入事件、loop 和 TTY 锁 |
| `axtest-pseudofs-usb` | 2 | 工作线程关闭与 USB 等时请求的完成结果回写 |

```sh
make -C kmiri starryos TEST=axtest-epoll
make -C kmiri starryos TEST=axtest-pseudofs-usb
make -C kmiri starryos TEST=axtest-futex-deadline CASE=futex_monotonic_deadline_repark_reports_etimedout_and_preserves_selected_wake
```

**超时测试。** 三项测试会主动等到 200 ms 窗口结束，再检查超时、已选中的唤醒与中断谁先生效。
运行器选中这些函数时，每个 MIR 基本块推进 32 ns，其他批次沿用 1 ns。
保留内核的时限、睡眠、重新阻塞和结果判据。三个超时用例分别用 `CASE` 启动，
其余按表中分组启动。未在同一次启动中运行 `axtest-phase4`。

**epoll 删除失败。** 嵌套对象的最后一次引用没有释放。追踪发现删除监听条目时
查找已经失败。判等使用 `Weak::ptr_eq`，只比较分配身份，原哈希却把
`dyn FileLike` 的虚表地址也算在内。同一个对象在两处转换时可以取得不同虚表。
改用文件描述符和数据地址求哈希后，原测试观察到子对象在拓扑锁外析构（`a76027d3b`）。
这是哈希与判等不一致导致的逻辑错误。

**USB 完成回写。** 内核测试创建用户线程、映射用户页并调用 ioctl。
测试注入传输完成结果，原内核负责回写请求指针、分包状态、长度和数据。
单核板的内核地址和用户虚拟地址可能重叠，调用时显式保留复制方向。
KMiri 的 RISC-V 适配层沿当前 Sv39 页表逐页翻译，关中断保护当页复制。
缺页时按原中断状态调用内核处理器，成功后重新查表，失败时返回未复制的字节数
（`2925605ce`）。首次写入还暴露了文末列出的缺页回调 UB。

原用例使用单页。补充验证临时将映射扩为两页，把 96 字节缓冲区放在第一页末尾前
6 字节，跨页回写和读回的原断言均通过。该变体未保留在源码中，也未重复计数。
以上结果不涉及真实 USB 控制器、GPU 或用户态指令执行。

### 第五阶段的运行方法与结果

前四阶段还剩 63 项。第五阶段按 13 组独立启动内核，通过其中 57 项。
第三阶段受根文件系统限制的重新挂载测试在此计入一次。
下表的组名加上 `axtest-` 即为 `TEST` 参数。

| 组名 | 通过数 | 验证范围 |
| --- | ---: | --- |
| `access`、`swap`、`advice` | 2 + 3 + 2 | 内存访问、内存压缩换页、大页拆分与策略回滚 |
| `mutation`、`page-cache` | 9 + 3 | 映射变更、文件页缓存、页表锁与中断状态 |
| `drm-event`、`drm-lock`、`drm-sync`、`drm-wait` | 5 + 6 + 4 + 2 | 事件清理、组合 fence、锁、同步对象与等待超时 |
| `ebpf`、`perf` | 5 + 5 | 探针读取、软件事件与回调 |
| `hooks` | 4 | 共享内存、单核 stop_machine、tracepoint、vsock |
| `block` | 7 | 块运行时读取 2 项、读写 4 项、可写 ext4 重新挂载 1 项 |

```sh
make -C kmiri starryos TEST=axtest-drm-event
make -C kmiri starryos TEST=axtest-ebpf
make -C kmiri starryos TEST=axtest-block
make -C kmiri starryos TEST=axtest-block CASE=writable_remount_preserves_concurrent_file_admission
```

`axtest-drm` 可合选 17 项，`axtest-phase5` 可合选 57 项。未验证同一次启动连续执行
全部 57 项。DRM 组使用内核的测试驱动，不需要 GPU。eBPF 读取内核地址时，
原生的 nofault 汇编入口在解释器中不可用。axcpu 在 KMiri 下调用可报告故障的
`kern_miri_copy`，用已复制长度判断本次读取是否完整。

#### 如何确认块测试执行了读写

内存根启动时，块测试找不到合适的设备会打印 `BLOCK_*_SKIPPED` 并返回成功。
只检查 KTAP 会把六项全部误计为通过。运行器现在拒绝这种输出，还逐项检查读取设备、
写入测试的功能记录，以及非零且相等的提交数与完成数。
本次单块、多块、跨描述符和混合读写分别提交和完成了 19、5、5、12 个请求。

选中块组或其中任意一项时，运行器用 e2fsprogs 的 `mke2fs` 在临时目录生成
1 MiB 的 ext4 文件系统，封装为 MBR 磁盘并放入 newc 归档。内核通过
`kmiri.scratch root=/dev/blk0p1 rw axtest.block_scratch=8:64` 选择磁盘根。
启动时根分区可能自动扩展到盘尾，因此写入区放在 LBA 8 至 71，根分区从 LBA 72 开始。
原有的分区保护、范围检查、写入后读回和恢复逻辑都保留。

ArceOS 的 KMiri 软件控制器提供一条队列，在内存中复制数据，并用软件调用块中断处理程序。
请求提交、完成回收、分区探测和 ext4 挂载均由内核执行。该路径不访问宿主块设备，
也没有验证真实 VirtIO 描述符链、硬件 DMA 或外部中断。

### 第六阶段的运行方法与结果

第五阶段结束时还有 6 项。第六阶段分 5 次启动双核内核，6 项均通过。
下表记录每次启动从开始到测试结束时的 IPI 分发完成次数，包含内核初始化期间的中断。
次数受交错影响，不作为固定期望值。

| TEST | 通过数 | CPU 0 / CPU 1 处理的 IPI | 原始用例与验证内容 |
| --- | ---: | ---: | --- |
| `axtest-smp-alloc` | 1 | 0 / 3 | `scope_ending_on_one_cpu_keeps_counting_on_another` 验证两个核上的审计区间重叠，一个结束后另一个仍能计数 |
| `axtest-smp-mm` | 1 | 0 / 4 | `memory_owner_replacement_preserves_pinned_snapshot` 验证 CPU 0 更换所有者时 CPU 1 持有的快照仍有效 |
| `axtest-smp-idle` | 1 | 4 / 7 | `idle_cpu_cycle_rejection_retains_active_mm` 验证 CPU 1 下线请求被拒后保留活动地址空间 |
| `axtest-smp-perf` | 2 | 4 / 10 | `cpu_group_disable_waits_for_member_enable_publication` 和 `group_disable_cannot_split_group_enable` 验证组停用和成员启用的发布顺序 |
| `axtest-smp-text` | 1 | 0 / 6 | `kernel_text_patch_leaves_the_text_mapping_unchanged` 验证临时别名写入后原映射的权限、页大小和物理页保持不变 |

```sh
make -C kmiri starryos TEST=axtest-smp-alloc
make -C kmiri starryos TEST=axtest-smp-mm
make -C kmiri starryos TEST=axtest-smp-idle
make -C kmiri starryos TEST=axtest-smp-perf
make -C kmiri starryos TEST=axtest-smp-text
```

`axtest-phase6` 和 `axtest-smp` 均能选择这 6 项，未验证在一次启动中连续执行全部用例。
本次还并行复跑了单核 `axtest-alloc` 的 2 项。双核编译产物单独放在
`target/kmiri-starry/smp2`，避免不同 SMP 配置相互覆盖依赖。

#### 双核启动与核间中断

运行器设置 `SMP=2`，机器配置使用 `num_cpus = 2`、`switch_rate = 0.01`、
`seed = 0`，Miri 种子也为 0，保留 Stacked Borrows。KMiri 在 MIR 基本块之间
交错推进两个 hart，任务分配与调度仍由内核决定。一次固定种子的结果只覆盖本次交错。

主核根据引导记录建立两个 CPU 区。板级 `cpu_boot` 经 `kern_miri_start_cpu`
启动 CPU 1，后者在独立启动栈上安装自己的 CPU 区，再切到可恢复的引导上下文，
经 `ax_plat::call_secondary_main` 进入 `rust_main_secondary`。当前任务、页表根、
引导上下文和定时器使能状态按 hart 保存。IPI 经 `kern_miri_ipi_send` 投递，
从统一的陷阱入口分发至内核处理程序。

主核和从核的普通日志可能交错或延迟。测试入口在运行时初始化屏障之后检查 CPU 数，
校验器同时要求 `KMIRI_SMP ready=2`、CPU 1 的 IPI 完成数非零以及完整的具名 KTAP 结果，
避免单核提前返回被误计为通过。删除就绪标记、将 CPU 1 计数改成零或删除文本修补记录，
校验器都会拒绝相应日志。

#### 内核代码页的验证边界

最初从 MIR 函数地址查询映射得到 `BadAddress`。现在由 rustc 将同一份
`mm/text_target.rs` 交叉编译成 RISC-V 对象，用 `riscv64-linux-musl-objcopy`
提取函数指令，经 initramfs 交给内核。内核分配页帧并建立只读可执行映射，
用原有 `write_kernel_text` 创建可写且不可执行的别名。板级配置关闭了硬件地址翻译，
因此在进入 `stop_machine` 前通过内核页表检查别名权限并取得对应的物理地址。

原用例写回相同的四字节。为排除未写入也能通过的情况，KMiri 先经别名写入取反后的
四字节，从原映射读回，再走原路径恢复，核对全部 18 字节和映射属性。
本次观察到 `KMIRI_TEXT rx_bytes=18 alias_write_restored`。
函数返回值断言执行的是同源 MIR。此结果覆盖单页映射、别名写入、跨核同步和撤销，
不覆盖 RISC-V 机器码取指、硬件指令缓存一致性或跨页修补。

### 模块优先级

`mm`、`task`、`file` 合计 241 项，占 74.6%。优先选择能在现有单核板上
检查内存所有权和对象生命周期的用例，再逐步引入调度、用户访存和设备依赖。
P0 至 P3 表示建议的先后顺序，难度为预估。同一模块内的用例可以分批推进。

| 优先级 | 顶层模块 | 注册数 | 主要验证内容 | 预计难度 |
| --- | --- | ---: | --- | --- |
| P0 | `alloc_audit_axtest` | 3 | 分配与释放审计，其中 1 项需要双核 | 单核低，跨核高 |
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

第一阶段选取了 `mm::aspace::vma` 的 15 项。先检查区间树修改和快照生命周期，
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

运行脚本已支持按组或单个函数选择测试。下表给出累计计划，实际进度以具名测试记录和 KTAP 汇总为准。

| 阶段 | 建议范围 | 累计目标 |
| --- | --- | ---: |
| 1 | 分配审计、VMA、页面索引、内存对象、地址选择和页帧管理 | 已分批通过 35 项 |
| 2 | COW、共享映射、文件描述符和管道 | 已分批通过 112 项 |
| 3 | 地址空间生命周期、进程、线程和系统调用 | 已分批通过 201 项 |
| 4 | futex、epoll、定时器和伪文件系统 | 已分批通过 260 项 |
| 5 | 内存策略、DRM、eBPF、perf、内核钩子及块设备 | 已分批通过 317 项 |
| 6 | 多核执行和内核文本修补 | 已分批通过 323 项 |

遇到依赖硬件或并发行为的测试时，先核对实际执行的代码路径。只在满足前置条件、
执行了目标断言后计入通过数。跨核分配审计在单核上会直接返回，就是一个例子。

| 需要扩展或验证的 KMiri 能力 | 受影响的测试 |
| --- | --- |
| 用户脚本按用户页表访问非恒等映射的缓冲区 | `mm`、`syscall`、`ebpf` |
| 跨页访问、权限检查与缺页重试 | COW、共享映射、用户缓冲区 |
| 内核任务调度、阻塞与唤醒 | futex、pipe、epoll |
| 虚拟时钟与定时器中断 | perf、timerfd、调度器 |
| 多核执行、核间中断和跨核 TLB 失效通知 | stop_machine、跨核分配审计、页面回收 |
| 软件块设备与临时测试盘 | 已验证异步块读写，压缩换页用例不涉及磁盘 |

## 继续扩展系统测试

第四阶段验证了内核主动复制用户缓冲区的路径。用户脚本仍需支持非恒等映射，
才能从用户访问一侧验证跨页复制、权限变化和缺页重试。
再用文件读写验证内核与用户态之间的数据往返。另一条可独立推进的路径是
`pid1-exit`，需要创建同组线程，观察同伴线程仍存活时的 `exit_group` 和最终清理。
需要 shell、动态链接器或具体用户指令行为的用例仍保留 QEMU 验证。
这些方向都未计入上表的通过结果。

## 原生内核与 KMiri 的差异

| 环节 | StarryOS 原生 RISC-V 平台 | KMiri 板 | 覆盖范围 |
| --- | --- | --- | --- |
| 启动 | 固件、启动汇编和 someboot 交接 | `miri_start` 读引导记录，安装 CPU 本地数据，切到保留的启动栈 | 替换固件和早期汇编 |
| 主核运行时 | `ax_runtime::rust_main` | 在同一函数中初始化分配器、地址空间、调度器、设备和中断 | 复用 ArceOS |
| 分配与切栈 | buddy-slab 分配器，可使用带保护页的虚拟栈 | 32 MiB 物理池，原分配器向解释器登记对象，连续分配的栈绑定 KMiri 上下文 | 不验证虚拟栈保护页 |
| CPU 和中断 | 测试配置使用四个 hart | 默认单核，第六阶段双核，定时器和 IPI 经原 IRQ 分发 | 验证双核交错，未验证四核或真实并行 |
| 地址空间 | SATP 指向 Sv39 根，硬件查表和缓存 | 内核建立三级页表，软件记录当前根并检查用户访问权限 | 无硬件 TLB 和 ASID |
| 根文件系统 | 引导参数和宿主提供的 initramfs | 系统测试读取相同的 `quiet rdinit=/init`，由内核解包 newc 并选择内存根 | 不依赖块设备 |
| 内核服务 | 原生链接段、动态调试、模块和设备 | 收集构造函数、作用域变量与跟踪点，调试输出走普通日志 | 文本测试修补同源指令镜像，不执行机器码或 C 模块打印回调 |
| 进程启动 | `init_candidates` 挂载伪文件系统，装载 ELF，创建初始线程 | 运行同一入口，使用用例 C 源码编译出的静态 ELF | 不使用宿主测试框架 |
| 用户执行 | CPU 执行 ELF 中的 RISC-V 指令 | 在返回用户态的位置调用 `kern_miri_user_step`，按脚本发出操作 | 不执行 libc、打印语句和用户机器码 |
| 设备 | 按平台提供串口、磁盘和网卡 | HAL 输出控制台，网络回环接口，块测试可用软件盘 | 无串口 TTY、外部网络、VirtIO 和硬件 DMA |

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
   信号种类和退出状态由内核决定。用户脚本成功读写目前要求单页恒等映射。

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

StarryOS 适配共定位 **15 处独立 UB**。其中 3 处出现在启动或 PID 1 路径，
1 处由组件单测发现，另 11 处由 `axtest_kernel` 暴露，与[各阶段适配汇总](#各阶段适配汇总)一致。
统计包括共用组件、KMiri 适配代码和测试夹具。第 10 项在两个测试组各触发一次，
因此下面共有 **16 份原始诊断**。

| 案例 | 首次暴露阶段 | 失效机制 | TGOSKits 修复提交 |
| --- | --- | --- | --- |
| [01 引导记录中的命令行指针](#starry-ub-01) | 启动适配 | 指针来源 | `92c9ea052` |
| [02 从对象头越界借用尾部数据](#starry-ub-02) | 启动路径 | 借用范围 | `d06615a3f` |
| [03 用两个独立静态对象的地址计算槽位](#starry-ub-03) | PID 1 启动 | 分配边界 | `334af7599` |
| [04 打印回调丢失函数指针来源](#starry-ub-04) | 第一阶段 | 函数指针 | `ad9a61ceb` |
| [05 空注册表请求零字节分配](#starry-ub-05) | 组件单测 | 分配器契约 | `aebeae45e` |
| [06 优先级继承等待树缓存失效的节点指针](#starry-ub-06) | 第二阶段 | 所有权转移 | `57125529b` |
| [07 从检查租约的共享引用恢复 Box](#starry-ub-07) | 第二阶段 | 销毁权限 | `22bfe59dd` |
| [08 在不可变零页上构造原子引用](#starry-ub-08) | 第三阶段 | 访问权限 | `63c2e9596` |
| [09 USB 回写触发缺页时无法调用处理函数](#starry-ub-09) | 第四阶段 | 函数指针 | `f5b698cad` |
| [10 从 fence 回调字段恢复整个 Arc](#starry-ub-10) | 第五阶段 | 借用范围 | `76ad58ed2` |
| [11 文件清理时读取移动前的驱动指针](#starry-ub-11) | 第五阶段测试夹具 | 所有权转移 | `9dc53e2a4` |
| [12 等待回调期间改写链表链接](#starry-ub-12) | 第五阶段测试夹具 | 内部可变性 | `ac1f0c85e` |
| [13 等待组合链重挂时修改 fence 标志](#starry-ub-13) | 第五阶段测试夹具 | 内部可变性 | `c2b5b10d0` |
| [14 跨核释放时把对象数据当作 slab 页头](#starry-ub-14) | 第六阶段 | 未初始化读取 | `bbf756e9f` |
| [15 撤销内核映射时丢失跨核回调来源](#starry-ub-15) | 第六阶段 | 函数指针 | `62777db9c` |

**如何读诊断。** 每例先列出修复前的原始报错和位置，再给出完整输出。
行号、分配编号和借用标签来自当次运行。若栈顶在 Rust 标准库，沿回溯找到第一个内核调用点，
再对照标签的创建范围和失效位置。涉及借用的结论以当次 Miri 的 Stacked Borrows 模型为准。
第 05 项保留了错误之前的警告，第 14 项的完整内存转储单独提供压缩文件。

**如何运行最小 PoC。** 每段 Rust 代码独立复现一条错误的内存操作，省略内核启动和设备依赖。
只在 Miri 中运行这些故意含有 UB 的示例。将任意一段保存为 `/tmp/poc.rs`，
在聚合仓库根目录使用已构建的解释器和匹配的宿主 Miri sysroot 执行以下命令。

```sh
toolchain=$(rustup show active-toolchain | cut -d' ' -f1)
export LD_LIBRARY_PATH="$(rustc --print sysroot)/lib:${LD_LIBRARY_PATH:-}"
tgoskits/target/kmiri-tools/release/miri \
    --sysroot "${XDG_CACHE_HOME:-$HOME/.cache}/miri/$toolchain" \
    --edition=2024 -Zmiri-seed=0 -Zmiri-permissive-provenance /tmp/poc.rs
```

15 个示例均已在 Miri 下触发相应类型的错误。复现时应比较违规操作和权限类型，
无需匹配地址或编号。要检查内核修复，可在对应版本查看 `git -C tgoskits show <提交号>`，
再用本章的启动命令运行相关组。第 14 项提交包含整块内存池的转储，查看代码时可加 `--format=`。

<a id="starry-ub-01"></a>

### 01 引导记录中的命令行指针

**原始诊断输出**

触发路径为加载内存根时的命令行解析。

```text
error: Undefined Behavior: constructing invalid value of type &[u8]: encountered a dangling reference (0x3fffffb0[noalloc] has no provenance)
--> platforms/axplat-dyn/src/kmiri_boot.rs:28:34
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include starryos-ub/01.txt}}
```

</details>

**问题分析**

解析 `rdinit` 前，`axplat_dyn::bootargs` 用引导记录第 8 个字构造字节切片。地址 `0x3fffffb0` 看似落在内存中，诊断却标为 `[noalloc]`。KMiri v1 在这里传入的是带来源的指针。按整数读出地址位后再构造指针，丢掉了访问字符串所需的来源。第 10 个字才是 initrd 的物理地址。

**问题解决**

修复提交 `92c9ea052`。用 `#[repr(C)]` 的 `BootPayload` 分别保存 `*const u8` 和物理地址，保留两个字段各自的长度。启动时一次发布记录，命令行直接从原指针构造切片，归档按物理地址映射。两条 PID 1 路径都要经过这里。

**最小 PoC**

示例用 `without_provenance` 明确表示只剩地址位。错误发生在构造切片时，无须读取第一个字节。

```rust,ignore
fn main() {
    let arg = b'x';
    let field = &arg as *const u8;
    let bits = unsafe { (&raw const field).cast::<usize>().read() };
    let p = std::ptr::without_provenance::<u8>(bits);
    let _ = unsafe { std::slice::from_raw_parts(p, 1) };
}
```

<a id="starry-ub-02"></a>

### 02 从对象头越界借用尾部数据

**原始诊断输出**

触发路径为挂载伪文件系统时读取当前文件系统上下文。

```text
error: Undefined Behavior: trying to retag from <6426054> for SharedReadOnly permission at alloc2360538[0x8], but that tag does not exist in the borrow stack for this location
   --> /home/zjp/.rustup/toolchains/nightly-2026-11-16-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/ptr/non_null.rs:453:18
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include starryos-ub/02.txt}}
```

</details>

**问题分析**

`ItemBox` 把 `Header` 和值放在同一块分配中。`Header::body` 从 `&Header` 计算值的位置，原诊断显示借用标签只覆盖 `[0x0..0x8]`，而 `Option<FsContextScope>` 从 `0x8` 开始。偏移算对了，头部借用仍无权访问后面的值。错误最终在 `NonNull::as_ref` 创建引用时暴露。

**问题解决**

修复提交 `d06615a3f`。由 `ItemBox::body` 从整块分配的原始指针计算值地址。头部引用只用于读取布局。初始化、读写和析构共用相同的偏移算法，使用 64 字节对齐的值检查头部填充。

**最小 PoC**

将对象缩成两个相邻的字段。从第一个字段派生的指针移到第二个字段后，创建引用就会触发重借用错误。

```rust,ignore
#[repr(C)]
struct Slot { header: u64, value: u64 }

fn main() {
    let slot = Slot { header: 1, value: 42 };
    let header = std::ptr::from_ref(&slot.header);
    let _ = unsafe { &*header.wrapping_add(1) };
}
```

<a id="starry-ub-03"></a>

### 03 用两个独立静态对象的地址计算槽位

**原始诊断输出**

触发路径为`pid1-exit-thread` 加载 `/init` 后安装文件描述符表。

```text
error: Undefined Behavior: `ptr_offset_from_unsigned` called on two different pointers that are not both derived from the same allocation
--> components/scope-local/src/item.rs:58:17
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include starryos-ub/03.txt}}
```

</details>

**问题分析**

`LocalItem` 保留的静态描述符引用与链接段数组中的条目可以属于两次独立分配。即使两个描述符代表同一个注册项，`offset_from_unsigned` 仍要求两个不同的指针来自同一分配。调整相减顺序只能保证差值非负。

**问题解决**

修复提交 `334af7599`。每个声明拥有唯一的非零大小静态标识，两份描述符引用同一标识。连续布局先计算候选槽位并校验范围及标识，独立布局按标识查找。`#[used]` 保留注册项。回归用两个类型和初值都相同的变量检查槽位互不影响。

**最小 PoC**

两个静态对象的首字节相同。先按地址排序排除负差值，仍能复现跨分配相减。

```rust,ignore
fn main() {
    static ITEM: u8 = 1;
    static TABLE: [u8; 2] = [1, 2];
    let a = &raw const ITEM;
    let b = TABLE.as_ptr();
    let (lo, hi) = if a < b { (a, b) } else { (b, a) };
    let _ = unsafe { hi.offset_from_unsigned(lo) };
}
```

<a id="starry-ub-04"></a>

### 04 打印回调丢失函数指针来源

**原始诊断输出**

触发路径为`axtest-alloc` 首次打印 `AXTEST_BEGIN`。

```text
error: Undefined Behavior: pointer not dereferenceable: pointer must point to some allocation, but got 0x434f5[noalloc] which is a dangling pointer (it has no provenance)
--> components/axtest/axtest/src/print.rs:30:4
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include starryos-ub/04.txt}}
```

</details>

**问题分析**

`set_printer` 将函数指针转成 `usize` 存入 `AtomicUsize`。`_print` 读出整数并按位转换为函数指针。即使原子存取有正确的发布顺序，按位转换也无法恢复调用所需的来源。执行器在输出 KTAP 计划前已经失败。

**问题解决**

修复提交 `ad9a61ceb`。打印槽改用 `AtomicPtr<()>`。注册、替换和读取都传递指针，非空时才恢复原打印函数签名。回归要观察计划、具名结果和汇总，不能只看内核启动。

**最小 PoC**

保留原子槽和一次无参调用，去掉格式化与控制台。

```rust,ignore
use std::sync::atomic::{AtomicUsize, Ordering};

fn print_line() {}

fn main() {
    let slot = AtomicUsize::new(print_line as *const () as usize);
    let bits = slot.load(Ordering::Acquire);
    let print = unsafe { std::mem::transmute::<usize, fn()>(bits) };
    print();
}
```

<a id="starry-ub-05"></a>

### 05 空注册表请求零字节分配

**原始诊断输出**

触发路径为`scope-local` 的 `registry_distinguishes_same_type`。

```text
error: Undefined Behavior: creating allocation with size 0
   --> components/scope-local/src/scope.rs:302:41
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include starryos-ub/05.txt}}
```

</details>

**问题分析**

测试镜像未保留注册段，`ScopeInner::new` 得到零个槽位。`Layout::array` 可以构造大小为零的布局，但把该布局交给全局分配接口违反其前置条件。诊断前的整数转指针警告和此次零字节分配错误需分开处理。

**问题解决**

修复提交 `aebeae45e`。空表保存满足槽位对齐要求的 `NonNull::dangling()`，创建和销毁都跳过分配器。非空表继续使用实际布局。空表回归同时覆盖构造和释放。

**最小 PoC**

只需长度为零的数组布局和一次 `alloc`。这里特意使用底层分配接口，容器通常已自行处理空布局。

```rust,ignore
use std::alloc::{Layout, alloc};

fn main() {
    let layout = Layout::array::<usize>(0).unwrap();
    let _ = unsafe { alloc(layout) };
}
```

<a id="starry-ub-06"></a>

### 06 优先级继承等待树缓存失效的节点指针

**原始诊断输出**

触发路径为`axtest-pipe-wait` 的 `pipe_wait_set_lock_remains_schedulable_like_linux_rt`。

```text
error: Undefined Behavior: trying to retag from <8591918> for SharedReadOnly permission at alloc3002802[0x0], but that tag does not exist in the borrow stack for this location
   --> /home/zjp/.rustup/toolchains/nightly-2026-11-16-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/ptr/non_null.rs:453:18
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include starryos-ub/06.txt}}
```

</details>

**问题分析**

插入 AVL 树前，代码从 `Box` 内容的可变借用取得 `NonNull` 并缓存为最小节点。随后移动 `Box` 时，新的独占借用使旧标签失效。查询优先级捐赠时又从缓存创建共享引用。诊断中同一范围先获得 `SharedReadWrite`，随后被 `Unique` 重借用覆盖。

**问题解决**

修复提交 `57125529b`。等待树单独拥有最小节点，其余节点保存在 AVL 树中。删除首项时提升后继，查询通过当前所有者借用节点。这样仍能直接访问首项，也消除了跨移动保存的裸指针。

**最小 PoC**

用 `Some(node)` 表示所有权移交。内存仍存活，失效的是移动前缓存的借用标签。

```rust,ignore
fn main() {
    let mut node = Box::new(1_u32);
    let cached = std::ptr::from_mut(&mut *node);
    let tree = Some(node);
    let _ = unsafe { &*cached };
    drop(tree);
}
```

<a id="starry-ub-07"></a>

### 07 从检查租约的共享引用恢复 Box

**原始诊断输出**

触发路径为`axtest-fd` 的 `installed_owner_retirement_closes_only_for_the_last_owner`。

```text
error: Undefined Behavior: trying to retag from <11485296> for Unique permission at alloc3197629[0x0], but that tag only grants SharedReadOnly permission for this location
    --> /home/zjp/.rustup/toolchains/nightly-2026-11-16-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/alloc/src/boxed.rs:1700:9
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include starryos-ub/07.txt}}
```

</details>

**问题分析**

销毁地址空间前，`destroy_runtime_address_space` 通过共享引用检查 `active_leases`。随后把这个引用转成可变指针传给 `Box::from_raw`。租约为零说明没有 CPU 占用该地址空间，但读取计数的引用只携带共享权限，无法授权销毁整个对象。

**问题解决**

修复提交 `22bfe59dd`。保留唯一拥有销毁权的 `AddressSpaceHandle`。若租约仍在，返回 `Active`。归零后，从句柄用 `with_exposed_provenance_mut` 恢复创建时由 `Box::into_raw` 显式暴露过的指针，再回收一次。

**最小 PoC**

`owner` 是原始拥有者，`view` 只允许读取。将后者强制转换为可变指针不会授予独占权限。

```rust,ignore
fn main() {
    let owner = Box::into_raw(Box::new(7_u64));
    let view = unsafe { &*owner };
    let p = std::ptr::from_ref(view).cast_mut();
    drop(unsafe { Box::from_raw(p) });
}
```

<a id="starry-ub-08"></a>

### 08 在不可变零页上构造原子引用

**原始诊断输出**

触发路径为`axtest-thread-sched` 的 `robust_owner_death_preserves_concurrent_waiters`。

```text
error: Undefined Behavior: trying to retag from <wildcard> for SharedReadWrite permission at alloc2953842[0x0], but no exposed tags have suitable permission in the borrow stack for this location
    --> /home/zjp/.rustup/toolchains/nightly-2026-11-16-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/sync/atomic.rs:2945:26
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include starryos-ub/08.txt}}
```

</details>

**问题分析**

这是 KMiri 用户访存适配引入的问题。只读匿名映射可以指向不可变零页。原实现把页表翻译结果统一转为 `&AtomicU32`，即使随后只执行加载，创建这个含内部可变性的引用也需要可写权限。对 `0x11000` 发起的操作在返回预期写故障之前就触发了 UB。

**问题解决**

修复提交 `63c2e9596`。页表遍历返回地址。原单核路径在关中断期间执行对齐的普通读取，比较相等后检查写权限，再用原子比较交换复核当前值。回归覆盖只读写故障、未映射读取故障和零页不变。此处的单核读法不能直接推广到并发写入场景。

**最小 PoC**

把共享零页缩成不可变静态量。即便只请求 `Relaxed` 加载，`from_ptr` 也已经尝试取得共享读写权限。

```rust,ignore
use std::sync::atomic::{AtomicU32, Ordering};

static ZERO: u32 = 0;

fn main() {
    let p = (&raw const ZERO).cast_mut();
    let word = unsafe { AtomicU32::from_ptr(p) };
    let _ = word.load(Ordering::Relaxed);
}
```

<a id="starry-ub-09"></a>

### 09 USB 回写触发缺页时无法调用处理函数

**原始诊断输出**

触发路径为`axtest-pseudofs-usb` 的 `iso_reap_writes_packet_results_to_user_memory_once`。

```text
error: Undefined Behavior: pointer not dereferenceable: pointer must point to some allocation, but got 0x3d268[noalloc] which is a dangling pointer (it has no provenance)
--> components/axcpu/src/trap/mod.rs:130:4
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include starryos-ub/09.txt}}
```

</details>

**问题分析**

USB 等时请求第一次向用户页回写时触发缺页。陷阱入口从整数槽恢复已注册的函数指针，在 `components/axcpu/src/trap/mod.rs` 调用时丢失来源。错误发生在进入缺页处理器之前，与 USB 分包内容无关。

**问题解决**

修复提交 `f5b698cad`。注册、取回旧处理器和分发全部改用 `AtomicPtr<()>`。空指针仍选择默认处理器。两项 usbfs 回归检查 URB 指针、长度、分包状态和缓冲区内容。

**最小 PoC**

移除设备与页表，只保留处理函数接收故障地址的调用。这里与第 04 项共享失效机制，但回调槽及修复位置不同。

```rust,ignore
fn fault(addr: usize) -> bool { addr != 0 }

fn main() {
    type Handler = fn(usize) -> bool;
    let bits = fault as *const () as usize;
    let handler = unsafe { std::mem::transmute::<usize, Handler>(bits) };
    let _ = handler(4096);
}
```

<a id="starry-ub-10"></a>

### 10 从 fence 回调字段恢复整个 Arc

**原始诊断输出**

触发路径为`axtest-drm-sync` 与 `axtest-drm-lock`。

`axtest-drm-sync`

```text
error: Undefined Behavior: trying to retag from <8986965> for SharedReadWrite permission at alloc3144684[0x0], but that tag does not exist in the borrow stack for this location
    --> /home/zjp/.rustup/toolchains/nightly-2026-11-16-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/ptr/non_null.rs:453:18
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include starryos-ub/10-drm-sync.txt}}
```

</details>

`axtest-drm-lock`

```text
error: Undefined Behavior: trying to retag from <10254837> for SharedReadWrite permission at alloc3554372[0x0], but that tag does not exist in the borrow stack for this location
    --> /home/zjp/.rustup/toolchains/nightly-2026-11-16-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/ptr/non_null.rs:453:18
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include starryos-ub/10-drm-lock.txt}}
```

</details>

**问题分析**

`FenceCallbackRegistration` 用 `Arc::into_raw` 为回调保留一份强引用，却把 `waiter.callback.get()` 交给 fence。回调位于 `repr(C)` 对象首部，地址与等待者相同。第一份诊断显示字段指针的权限从 `0x10` 开始，回收强引用还需要访问位于 `0x0` 的引用计数。两组分别在唤醒等待者和竞争注销时触发同一问题。

**问题解决**

修复提交 `76ad58ed2`。注册和注销均从 `Arc::into_raw` 返回的原始指针转换出首字段地址。这样既满足回调 ABI，又保留恢复原强引用所需的来源。完成或成功注销的一方负责释放这份引用，两者不能重复回收。

**最小 PoC**

即使结构体只有一个字段，`Arc` 的引用计数仍在值之前。示例保留了一份强引用，却错误地从字段指针恢复它。

```rust,ignore
use std::{cell::UnsafeCell, sync::Arc};

#[repr(C)]
struct Waiter { callback: UnsafeCell<u32> }

fn main() {
    let waiter = Arc::new(Waiter { callback: UnsafeCell::new(0) });
    let _owner = Arc::into_raw(Arc::clone(&waiter));
    let field = waiter.callback.get();
    drop(unsafe { Arc::from_raw(field.cast::<Waiter>()) });
}
```

<a id="starry-ub-11"></a>

### 11 文件清理时读取移动前的驱动指针

**原始诊断输出**

触发路径为`axtest-drm-event` 的 `event_cleanup_survives_read_cancel_and_orphan_delivery`。

```text
error: Undefined Behavior: attempting a read access using <7631494> at alloc2670459[0x68], but that tag does not exist in the borrow stack for this location
   --> os/StarryOS/kernel/src/compat/drm/display/mode_object.rs:87:9
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include starryos-ub/11.txt}}
```

</details>

**问题分析**

测试先从 `&*driver` 取得驱动指针交给 `drm_dev_alloc`，随后把拥有驱动的 `Box` 移入 `Files`。移动令旧标签失效。直到 `drm_file_free` 清理对象时，设备才经旧指针读取驱动字段，因此报错位置落在 `mode_object.rs`。

**问题解决**

修复提交 `9dc53e2a4`。由 `Files` 持有 `Arc<DrmDriver>`，使用 `Arc::as_ptr` 取得供设备读取的指针。夹具在文件清理完成前一直持有强引用，移动夹具不再重新声明对驱动的独占访问。

**最小 PoC**

`old.read()` 模拟延迟到清理阶段才进行的读取，驱动在读取之后才释放。

```rust,ignore
struct Files { driver: Box<u32> }

fn main() {
    let driver = Box::new(42);
    let old = std::ptr::from_ref(&*driver);
    let files = Files { driver };
    let _ = unsafe { old.read() };
    drop(files.driver);
}
```

<a id="starry-ub-12"></a>

### 12 等待回调期间改写链表链接

**原始诊断输出**

触发路径为`axtest-drm-event` 的 `composite_arrays_preserve_slots_errors_and_deadlines`。

```text
error: Undefined Behavior: not granting access to tag <9497555> because that would remove [SharedReadOnly for <9919141>] which is strongly protected (i.e. it is in use as a function argument)
   --> os/StarryOS/kernel/src/compat/drm/runtime/list.rs:131:9
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include starryos-ub/12.txt}}
```

</details>

**问题分析**

`Callback::wait(&self)` 的共享参数在调用期间受保护。工作线程通过 `list_splice_init` 改写内嵌 `DmaFenceCb` 的链接字段，写入会移除受保护的只读标签。fence 锁能串行化链表操作，但普通共享字段仍不能在这份借用存续期间被改写。

**问题解决**

修复提交 `ac1f0c85e`。只将回调节点放入 `UnsafeCell`，继续由 fence 锁同步写入。从完整回调对象派生首字段指针，通知时仍可访问其余字段。其余只读数据不需要放宽借用限制。

**最小 PoC**

把工作线程的摘链操作压缩为等待函数内的一次写入。共享参数仍在使用，单线程即可暴露冲突。

```rust,ignore
struct Callback { prev: usize }

fn wait(cb: &Callback, link: *mut usize) {
    unsafe { link.write(0) };
    std::hint::black_box(cb.prev);
}

fn main() {
    let mut cb = Callback { prev: 1 };
    let link = &raw mut cb.prev;
    wait(&cb, link);
}
```

<a id="starry-ub-13"></a>

### 13 等待组合链重挂时修改 fence 标志

**原始诊断输出**

触发路径为`axtest-drm-event` 的 `composite_chain_rearms_mixed_deep_members`。

```text
error: Undefined Behavior: not granting access to tag <12722070> because that would remove [SharedReadOnly for <12552995>] which is strongly protected (i.e. it is in use as a function argument)
    --> os/StarryOS/kernel/src/compat/drm/sync/dma_fence.rs:381:27
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include starryos-ub/13.txt}}
```

</details>

**问题分析**

观察者等待 `armed` 通知时，共享借用覆盖了整个 `FenceOwner`。组合链重挂成员时，`arm_ordinary_locked` 对内嵌 `DmaFence` 的标志字执行 `fetch_or`。第 12 项修复的是回调链表节点，这里被冻结的是另一个对象里的 fence 本体。

**问题解决**

修复提交 `c2b5b10d0`。将首字段改为 `UnsafeCell<DmaFence>`，保留原始布局和 fence 同步。等待者可以继续读取观察字段，重挂路径可以更新 fence 状态。原子操作仍负责并发同步。

**最小 PoC**

观察者只读取 `armed`，但传入的 `&Owner` 同时保护着普通字段 `flags`。把标志字地址当作原子指针不能解除这份保护。

```rust,ignore
use std::sync::atomic::{AtomicU32, Ordering};

struct Owner { flags: u32, armed: bool }

fn observe(owner: &Owner, flags: *mut u32) {
    unsafe { AtomicU32::from_ptr(flags) }.fetch_or(1, Ordering::Relaxed);
    std::hint::black_box(owner.armed);
}

fn main() {
    let mut owner = Owner { flags: 0, armed: false };
    let flags = &raw mut owner.flags;
    observe(&owner, flags);
}
```

<a id="starry-ub-14"></a>

### 14 跨核释放时把对象数据当作 slab 页头

**原始诊断输出**

触发路径为`axtest-smp-perf` 的 `group_disable_cannot_split_group_enable`。

以下两段分别取自首条报错和分配转储。

```text
error: Undefined Behavior: reading memory at alloc157233[0x15dd010..0x15dd014], but memory is uninitialized at [0x15dd010..0x15dd014], and this operation requires initialized memory
--> memory/buddy-slab-allocator/src/slab/page.rs:157:29
```

```text
alloc157233 (kernel allocator pool, size: 33554432, align: 4096) {
    0x15dd010 │ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ __ │ ░░░░░░░░░░░░░░░░
```

[下载完整诊断与内存转储](starryos-ub/14.txt.gz)（gzip 约 6 MiB，解压约 238 MiB）。
可用 `gzip -dc 14.txt.gz | less` 分页查看。

**问题分析**

另一 CPU 回收 `TaskContext` 时，远程释放路径从对象所在页向前寻找 slab 页头。多页 slab 只有首部存放页头，后续页可能从未初始化的对象字节开始。旧逻辑先读候选位置的 `slab_bytes`，再检查魔数。读这个字段本身就要求四个字节已经初始化。转储中 `0x15dd010` 处的 `__` 表示未初始化，不能当成零。

**问题解决**

修复提交 `bbf756e9f`。释放入口保留原始 `Layout`，经 `dealloc_remote` 传给 `remote_free_object`。大小类决定 slab 占用的页数，buddy 分配器按整块大小对齐，因此可以将对象地址按整块大小向下对齐，直接取得首部。远程队列和通知位仍按原协议工作。组件回归特意选择第一页之后的对象。

**最小 PoC**

用两个 4 KiB 页表示一个 slab，首部的长度字段位于页内偏移 16。第二页相同位置属于对象区，读取它不需要真正启动第二个 CPU 就会失败。

```rust,ignore
use std::mem::MaybeUninit;

fn main() {
    let mut pages = [MaybeUninit::<u32>::uninit(); 2048];
    pages[4].write(8192);
    let _ = unsafe { pages[1024 + 4].assume_init() };
}
```

<a id="starry-ub-15"></a>

### 15 撤销内核映射时丢失跨核回调来源

**原始诊断输出**

触发路径为`axtest-smp-text` 的 `kernel_text_patch_leaves_the_text_mapping_unchanged`。

```text
error: Undefined Behavior: pointer not dereferenceable: pointer must point to some allocation, but got 0x2dca1[noalloc] which is a dangling pointer (it has no provenance)
--> platforms/ax-plat/src/irq.rs:176:21
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include starryos-ub/15.txt}}
```

</details>

**问题分析**

撤销临时映射需要远程 TLB 刷新。`PlatIrqOps::run_on_cpu_sync` 在本核可直接调用传入的函数，跨核时却需要读取 `RUN_ON_CPU_SYNC`。旧实现把分发函数保存为整数，恢复后第一次间接调用即出现 `[noalloc]`。单核路径绕过该槽，因而没有暴露问题。

**问题解决**

修复提交 `62777db9c`。用 `AtomicPtr<()>` 保存 `RunOnCpuSync`，判空后按原签名恢复。未注册时仍返回 `Unsupported`，保留 Release 发布和 Acquire 读取。双核回归同时核对 CPU 1 的 IPI 处理记录、别名写入和原映射恢复。

**最小 PoC**

保留目标 CPU 参数和内层回调。失去来源的是外层分发函数，出错时尚未进入内层回调。

```rust,ignore
type CrossCall = unsafe fn(usize, fn());

unsafe fn dispatch(_: usize, f: fn()) { f() }

fn main() {
    let bits = dispatch as *const () as usize;
    let call = unsafe { std::mem::transmute::<usize, CrossCall>(bits) };
    unsafe { call(1, || {}) };
}
```
