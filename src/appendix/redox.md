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

## 诊断记录

- `bf4a35ed` 修复调度夹具发布独占重借用后又经原引用写入的问题。
  原断言保留，原生定向测试和 KMiri 均通过。
- `658c581b` 修复 SRAT 从共享 CPU 切片派生相邻可写区的问题。
  两段现在都从原始分配指针派生，描述符偏移保持 1024 字节。
  无 ACPI 表的 BSP 路径也会初始化这些数组。原始诊断保留在各自提交正文中。
- `2ca9165b` 修正初始引用计数断言。分配时只有占用标志，写入后才有首个引用。
  这次是内核断言失败，解释器没有报告 UB。
- `f80b5c0e` 保留栈上初始入口的函数指针来源。之前按整数写入再按函数指针调用，
  KMiri 在跳转时报无来源的悬空指针。保留相同槽宽并直接写函数指针后，任务能运行和恢复。
  提交正文包含完整诊断。

### 上游同步后的回归

合并 `6875d39e` 后，调度器仅将允许进入用户态的任务加入运行队列。`boot` 的工作任务沿用内核入口，创建时声明可进入用户态。启动栈由空闲上下文持有。工作窃取测试曾报告三个 512 字节的浮点状态缓冲区泄漏。提交 `24535021` 让测试中的 AlignedBox 通过 System 成对申请和释放，保留内核分配器和泄漏检查。单核启动和 12 步用户脚本也已通过定向复测。

## Rust 用户程序

从聚合仓库进入 Redox 执行 `./kmiri.sh program`。临时 Cargo 清单加载 `user-programs/redox/console.rs` 和 `kmiri-user`，独立内核的构建依赖保持不变。引导页与脚本共用，但系统调用由 Rust 程序根据返回结果发起。程序读取元数据中的能力编号和描述符，使用打开操作返回的 fd 1 写入 13 字节。输出与 relibc 的 `tests/expected/unistd/write.stdout` 一致，关闭后写入返回 EBADF。时间写入未映射页、只读页及横跨 0x1ff8 的缓冲区均返回 EFAULT。能力计数保持不变，跨页复制在前一页留下了已写入的前缀。

65535 是测试结束信号。分派器返回 ENOSYS 后，适配层调用原生 `exit_this_context`。BSP 回到空闲上下文，检查任务已正常终止、不在运行且已脱离地址空间，移除无父进程的引导任务并检查弱引用失效。再次启动同一程序，确认两次退出后占用帧数相等、唤醒列表为空，最后打印 `Redox program exit OK`。这里的观察者是 BSP，尚未执行用户态父进程的 wait。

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

### AArch64 引导

在 Redox 下用 `./kmiri.sh arm-boot` 检查页映射、堆和调度，用 `./kmiri.sh arm-user` 检查用户态引导与系统调用。再运行 `./kmiri.sh arm-console` 检查 Rust 控制台程序两轮退出和回收。三个入口均使用单核，和上表中的 5 项 AArch64 解析单测分开计数。原生构建可用 `cargo check --locked -Zbuild-std=core,alloc --bin kernel --target aarch64-unknown-linux-gnu` 检查。

### 块设备

`./kmiri.sh block` 只在命令行标记为 block 时执行。成功日志依次包含 `Redox block cancellation OK`、`Redox block IRQ and IOERR OK` 和 `Redox block DMA released`。磁盘由解释器初始化，测试不读写宿主块设备。

### 在线断开

`./kmiri.sh program scheme/live-disconnect` 在收到 OpenAt 后关闭套接字。查看客户端的三次返回值，依次为 −19、−9、−19。只有服务和客户端都正常退出、两轮资源计数一致时，才会显示 `Redox program exit OK`。
