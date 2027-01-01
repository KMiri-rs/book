# Redox 测试的 Rust 重写规则
r[redox.tests.overview]

将上游 C 测试迁移到 KMiri 时，优先只翻译测试程序，保留原始 relibc 和 Redox 内核的执行路径。
这样 KMiri 可以检查 C ABI 入口的裸指针访问、参数转换、errno 处理、描述符管理以及内核中的内存访问。
直接发起系统调用也能验证内核行为，但无法据此判断被绕过的 relibc 代码是否正确。

**先确认实际执行了哪份测试。** 上游文件未改动、Rust 测试主体可复用、原始库函数得到执行，是三个独立的判断。记录时分别列出测试入口、替换的依赖和保留的断言。可对照 [`write.c` 的逐项分析](redox-userspace-support.md#r-redox.user.port.upstream)。TOML 重放可以验证内核请求，但不执行 Rust 测试函数，也不能按下面的 L2 计入 Rust 翻译数量。

## 如何判定适配等级
r[redox.tests.levels]

先核对上游测试要验证的行为，再根据实际执行路径分级。**Rust 重写以 L1 为目标。**

| 等级 | 实际执行路径 | 验收与统计 |
| --- | --- | --- |
| L0 原件 | 上游原始 C 程序 → 原始 relibc → Redox 内核 | 通过上游判据，计入原件跑通 |
| L1 完整翻译 | Rust 翻译程序 → 原始 relibc → Redox 内核 | 保留全部上游判据，计入完整等价适配 |
| L2 系统调用 | Rust 程序 → 系统调用 → Redox 内核 | 保留上游可观察行为，但绕过了部分或全部 relibc 实现，单列统计 |
| L3 部分场景 | Rust 程序 → 部分被测路径 | 缺少上游关键操作、分支或判据，列明缺口，单列统计 |

即使经过真实内核，只要缺少关键判据，就按 L3 记录。运行失败、跳过、尚未审计分别标记，不计入通过数。
同一上游测试有多个实现时，覆盖总数按上游测试 ID 去重，保留已验证的最高等级。重复运行两轮只计一次。
上游纯库测试若无需进入内核，另行统计。

[Redox 适配总表](redox.md)中最初记录的 10 个 Rust 场景采用较宽的统计口径。
[按执行路径复核](redox-userspace-support.md#r-redox.user.library.coverage)后，9 项为 L1，其中 [管道测试](redox-userspace-support/fork.md#r-redox.user.fork.pipe)按 `pipe.c` 的判据评定，另有 1 项是 ACID 原始 syscall 接口验证。运行器的 `Rust equivalent` 标签仅说明使用了 Rust 测试入口，等级见 `audit_level`。

另有[源文件存在但默认清单未选中的线程用例](redox.md#r-redox.coverage.system)。运行器已验证两轮 `relibc/pthread/thread_fork`，结果为 `passed`，等级为 `pending`。运行成功、翻译等级和清单归属要分别核对。

## 转换与审查清单
r[redox.tests.checklist]

| 检查项 | 要求 |
| --- | --- |
| 一一对应 | 为每个用例记录上游仓库、版本、源码路径和测试 ID。拆分子场景后仍归到同一上游 ID。 |
| 输入与环境 | 保留参数、字节内容、长度、标志位、边界值、初始文件和权限。说明预置环境如何建立。 |
| 操作顺序 | 保留调用顺序、进程关系、缓冲区生命周期、描述符共享和关闭时机。 |
| 断言 | 逐条映射上游检查，包括辅助宏隐含的条件。可以增加断言，不能删除或弱化原有判据。 |
| 错误路径 | 保留非法输入、失败返回值和上游检查的 errno。区分内核错误码与 libc 对调用者可见的结果。 |
| 输出 | 优先复用上游期望文件，逐字节比较程序输出。空输出也要核对，内核日志与程序输出分开处理。 |
| 原始实现 | L1 调用原始 relibc 对应入口，保留内部转换和 Redox 平台封装。仅复用某个辅助函数不足以判为 L1。 |
| 内核路径 | 对系统测试核实内核启动、任务调度、实际系统调用、相关服务和任务退出。记录必须经过的函数或可观察事件。 |
| 测试替身 | 可以准备初始数据，不能直接填入被测操作的预期结果。记录哪些外部资源由内存盘或其他模型提供。 |
| 可复现性 | 保存运行命令、源码版本、输入摘要、种子、检查选项、日志、实际结果和仍未覆盖的部分。 |

## 测例：文件创建
r[redox.tests.create]

上游 [`Redox/relibc/tests/fcntl/create.c`][create-c] 以模式 `0755` 创建 `create.out`，写入
`Hello World!\n`，然后关闭文件。原程序检查创建返回非负描述符、写入未返回 −1、关闭返回 0。
下面是 L1 的翻译示意，假设已从被测 relibc 引入对应函数。

```rust,ignore
let data = b"Hello World!\n";
// SAFETY: 路径以 NUL 结尾，写入期间 data 的全部 13 字节均可读。
let fd = unsafe { creat(c"create.out".as_ptr(), 0o755) };
assert!(fd >= 0);
let written = unsafe { write(fd, data.as_ptr().cast(), data.len()) };
assert_ne!(written, -1);
assert_eq!(written, 13); // 额外检查短写
assert_eq!(close(fd), 0);
```

当前 [`user-programs/redox/ipc.rs`][ipc] 通过 `SYS_OPENAT_INTO2` 创建文件，额外重开并核对内容和 EOF。
这些断言加强了文件系统验证，但没有执行 relibc 的 `creat` 入口。另一路 [Rust 翻译入口][original-file] 已调用原始 relibc 的 `creat`。判定 L1 时仍需逐项核对上游检查和预期的空标准输出。

## 测例：描述符复制
r[redox.tests.dup]

上游 [`Redox/relibc/tests/unistd/dup.c`][dup-c] 先用 `dup` 自动分配描述符，打印新旧编号之差，
再用 `dup2` 重定向标准输出并通过 `printf` 写入文件。

系统调用对照客户端显式指定目标 5 和空闲的描述符 1，检查共享偏移、关闭原描述符后继续读取以及重定向后的文件内容。该版本缺少自动分配、替换已打开的标准输出和原始 `printf`，归为 **L3**。

[原始库版本][original-dup]让 `dup(4)` 自动分配 fd 5，比较新旧编号差并核对 [`dup.stdout`][dup-expected]。关闭原读描述符后，副本从共享偏移继续读取。重新打开文件后，`dup2(4, 1)` 替换已打开的标准输出，`printf` 写入文件，再刷新、重开并检查内容。该版本归为 **L1**。核对日志时需要看到客户端从 4 复制到 5 并返回 5，取得文件表能力时的同号系统调用不能代替这一步。

## 如何验收单个用例
r[redox.tests.acceptance]

在 `Redox` 目录逐项串行执行，每次选择尚不存在的输出目录，避免不同用例共用构建产物时发生混淆。

```sh
python3 redox-os/scripts/kmiri-case.py relibc/fcntl/create /tmp/redox-create-review
```

1. 对照上游源码和期望文件，列出每项判据在 Rust 程序或运行器中的检查位置。
2. 核对 `result.json` 的用例、版本、参数和退出状态，检查 `console.log` 中两轮调用的参数、返回值、任务退出与资源回收。
3. 区分运行通过和等价审计。默认系统调用路径仅对 [`write.stdout`][expected] 和 [`pipe.stdout`][pipe-expected] 自动核对预期输出，其他用例应另行核实对应判据。
4. 在[适配总表](redox.md)记录等级、通过状态、未覆盖行为和新增 UB。发现 UB 时保留原始诊断、原因分析、修复说明、最小复现和同路径复测结果。

## 接入原始 relibc 的设计
r[redox.tests.libc]

[用户态测试与内核切换](redox-userspace-support.md#r-redox.user.write)以 `relibc/unistd/write` 为例，说明原始 C ABI 入口怎样写出 13 字节并报告关闭描述符后的错误。[阶段 3 的构建和参数传递](redox-userspace-support.md#r-redox.user.libc.integration)说明哪些代码在临时构建中替换。以下按实现依赖说明其余测试如何沿用这条路径。
文中 relibc 源码路径均相对 `Redox/relibc/`。

### 先找出当前绕过的代码
r[redox.tests.libc.paths]

[`user-programs/redox/console.rs`][console] 通过 `#[path]` 引入 [`src/platform/redox/calls.rs`][calls]，
向 `calls::write` 传入复制字节并发起系统调用的闭包。这段代码复用了描述符转换。
切换到 `--libc original` 后，[实际的写入路径](redox-userspace-support.md#r-redox.user.write.buffer)如下。

```text
Rust 翻译的 tests/unistd/write.c
  → header::unistd::write                 src/header/unistd/mod.rs
  → Sys::write                            src/platform/redox/mod.rs
  → calls::write                          src/platform/redox/calls.rs
  → redox_rt::sys::posix_write → wrapper  redox-rt/src/sys.rs
  → syscall::write → KMiri 用户内存与系统调用桥接
  → Redox 内核 SYS_WRITE → debug scheme 或在线 RedoxFS
  ← syscall::Result → Errno → or_minus_one_errno → C 返回值与线程 errno
```

原始 `write` 根据指针和长度构造切片。`wrapper` 访问当前线程控制块并处理信号和重试。
[`src/error.rs`][errno] 的 `or_minus_one_errno` 在失败时设置 [`src/platform/mod.rs`][platform] 的线程局部
`ERRNO` 并返回 −1。若从测试中直接调用 `calls::write`，上述三个环节都没有得到完整验证。

### 让解释器加载同一份 Rust 实现
r[redox.tests.libc.build]

1. [`prepare.py`][prepare] 在临时副本中把 relibc 的库类型从 `staticlib` 改成 `rlib`，供用户测试通过 Rust 模块路径调用实际的 `extern "C" fn`。常规构建清单保留原来的 C 库输出。
2. 当前运行器使用 `x86_64-unknown-linux-gnu`。在专用构建配置中显式选择 Redox 平台模块，
   启用 `redox-rt`、`redox_syscall` 等相应依赖，排除 Linux 系统调用后端。
   核对实际依赖版本、常量、类型布局与内核使用的 ABI。不要给整个依赖图伪造 `target_os`。
3. 隔离 [`src/lib.rs`][lib] 的全局分配器、panic 与 OOM 处理器、启动符号和 C 符号导出，避免与内核或宿主库冲突。
   保留原始函数体、调用约定、指针转换和错误处理。若完整模块树暂时不能编译，可将所需原函数移入两种构建
   共同引用的源码模块，原路径重导出。禁止为 KMiri 复制一套简化的 libc 函数。
4. 先用定向类型检查验证专用入口与原生 Redox 库，再在 KMiri 中调用原始 `write`。
   记录入口、Redox 后端和系统调用三个位置的命中证据。如果只能构建、选中了 Linux 后端或调用了旧闭包，
   仍停留在编译验证阶段。

### 初始化线程和进程状态
r[redox.tests.libc.runtime]

在 [`Redox/src/startup/memory/kmiri/user.rs`][enter] 已有的用户任务启动和退出边界接入运行时。
先验证 KMiri 用户执行流与 Rust 线程局部存储的对应关系，不能假设一个用户任务天然对应一个宿主线程。

| 状态 | 接入方式 | 最小反例 |
| --- | --- | --- |
| 线程控制块（TCB）、信号屏蔽与 errno | 在第一次 libc 调用前初始化 TCB 和 TLS，切换时按用户线程恢复，退出后释放。保留 `wrapper` 的信号保护和重试逻辑。 | 两个任务分别触发不同错误，交替调度后各自读回原 errno。 |
| 文件描述符表 | 由内核向客户端交付其自身文件表的能力。用 `FdTbl::init_from_fd` 刷新并读取真实表，核对预置描述符。 | 关闭后旧编号失效，重开时可复用。另一个进程的同号描述符不受影响。 |
| 工作目录、umask 与堆 | 给客户端提供在线卷的目录能力，按 `path::set_cwd_manual` 所需形式初始化工作目录。为路径和文件表分配建立用户态堆，按进程隔离状态。 | 相同相对路径在不同目录解析到不同文件。改变 umask 后检查实际创建权限。 |

先完成第一行并由引导程序预置标准输出，验证 `write`。后两行在切换到原始 `close`、`creat` 前完成。
当前在线客户端取得的卷根描述符与进程文件表能力用途不同，不能相互替代。检查文件表刷新、读取和扩容所需的内核服务；
若引导环境尚未提供，先补齐能力交付，不在测试中手填可用编号或伪造刷新结果。

### 在系统调用边界桥接用户内存
r[redox.tests.libc.memory]

[`user-programs/kmiri-user/src/lib.rs`][user] 区分 Rust 局部内存和内核能访问的用户虚拟地址。
在 `redox_syscall` 仍持有带类型的切片或路径参数时接入传输层，复用 `kmiri_user::UPtr` 和
`kmiri_user::syscall`。不要等指针全部转为整数后再猜测参数类型和缓冲区长度。

| 参数 | 桥接规则 |
| --- | --- |
| 描述符、标志、长度 | 按原 ABI 传递。保留上层的参数校验和编号分配。 |
| 写入数据、路径、元数据 | 按本次调用在当前地址空间保留有界、满足对齐要求的用户缓冲区。检查长度和地址溢出，按各自 ABI 复制输入。 |
| 读取数据 | 成功时先确认返回字节数不超过请求，再只回填有效前缀。短读保留尾部哨兵，EOF 和失败不改动读缓冲区。 |
| 返回值 | 内核原始结果只解码一次，沿用 syscall 的错误转换，再由 relibc 设置 errno。传输层不直接返回 C 风格的 −1。 |

缓冲区必须跨阻塞和任务切换保持有效，完成或失败后回收。先支持同步、单缓冲区的读写。
重叠缓冲区、异步持有的指针、共享映射需要单独设计生命周期，不能套用随调用释放的复制方案。
对无效用户地址的内核 EFAULT 测试继续使用原始系统调用入口，不能为了触发 EFAULT 在 Rust 中先构造无效切片。

### 按依赖顺序迁移测试
r[redox.tests.libc.order]

| 顺序 | 上游入口与关键路径 | 通过条件 |
| --- | --- | --- |
| 1 | `unistd/write` 经原始 `write`、Redox `Sys` 和 `posix_write` | 每轮标准输出与 [`tests/expected/unistd/write.stdout`][expected] 一致，返回 13。另测已关闭的正描述符，要求内核返回 EBADF，C 入口返回 −1 且 errno 为 EBADF。 |
| 2 | `fcntl/create` 经 `creat → open → Sys::openat → libredox::openat → path::openat`，再经原始 `write` 和 `close` | 验证可变参数中的模式、umask、相对路径、自动编号和关闭后的表状态。上游标准输出为空，重开读回 13 字节。 |
| 3 | `unistd/fsync`、`unistd/ftruncate` 经对应 libc 入口和在线 RedoxFS | 保留上游文件准备条件、描述符操作与路径操作的区别。检查同步、长度、只读拒绝、短读尾部和 EOF。 |
| 4 | `unistd/dup` 经 `Pal::dup → fcntl(F_DUPFD)` 和 `redox_rt::sys::dup2 → fdcntl` | 自动选择空闲编号，替换已占用的标准输出，验证原始 printf 输出、文件内容和共享偏移。 |
| 5 | [`unistd/pipe` 调用 relibc 的单线程 fork](redox-userspace-support/fork.md#r-redox.user.fork.example) | 区分执行流与 PID，核对父子返回、页隔离、12 字节消息、EOF 和两次退出。拒绝旧的独立子程序入口。 |
| 6 | [工作线程发起 fork](redox-userspace-support/fork.md#r-redox.user.fork.worker.futex) | 每轮四个线程各循环三次，逐线程关联输出、正 PID、回收和休眠，核对子任务返回零并退出，最后汇合四次。 |

`creat` 内部实际调用可变参数函数 `open`。先单独验证解释器能传递并读取 `mode_t`。
若可变参数、TLS、信号或 stdio 尚未支持，记录首个受阻调用与诊断。绕过该调用的结果按实际等级保留，
不能直接升级为 L1。未触发信号的普通写入也不能证明中断重试路径已经通过。

### 让运行结果可以复核
r[redox.tests.libc.audit]

在 [`Redox/redox-os/scripts/kmiri-case.py`][runner] 中保留现有场景作为对照，通过 `--libc original` 为同一测试 ID 选择原始 relibc 路径。有两种路径的用例使用相同的输入、随机种子和检查选项，串行运行到不同目录。`relibc/pthread/thread_fork` 仅支持 `--libc original`，按上游 C 源码和同一执行流的日志核对。
对照用于定位差异，最终以原始测试判据为准。

- 扩展 `result.json`，分别记录执行状态、请求路径、实际命中的入口、审计等级、未覆盖项和输出比较结果。
  将原始测试、期望文件、实际编译的 relibc、redox-rt、syscall 源码和构建配置纳入摘要。
- 分离客户端标准输出与内核调试日志。逐轮核对返回值、errno、输出、文件副作用、任务退出和回收情况。
  负描述符可能在平台转换层提前失败，需与已关闭的正描述符分开检查。
- 为运行器增加反例。缺少原始入口证据、输出不符或回退到系统调用版时，即使出现
  `Redox program exit OK`，也不得记为 L1。完成审计后再更新[路线图](redox-roadmap.md)和总表。

[calls]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/src/platform/redox/calls.rs
[console]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f6c5ce2c3cd9573019af15016c75a10eeabe6f3/user-programs/redox/console.rs
[create-c]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/tests/fcntl/create.c
[dup-c]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/tests/unistd/dup.c
[dup-expected]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/tests/expected/unistd/dup.stdout
[enter]: https://github.com/KMiri-rs/Redox/blob/a98d43ba3f39a7607cad38b1f34664ba38b4aa25/src/startup/memory/kmiri/user.rs#L71-L148
[errno]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/src/error.rs
[expected]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/tests/expected/unistd/write.stdout
[ipc]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f501e08eda16bce4bb371c66f8e6599bd3ca399/user-programs/redox/ipc.rs
[lib]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/src/lib.rs
[pipe-expected]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/tests/expected/unistd/pipe.stdout
[platform]: https://github.com/KMiri-rs/relibc/blob/d7cf1d6c9f2bfbc896109819f6c402812b602f01/src/platform/mod.rs
[runner]: https://github.com/KMiri-rs/redox-os/blob/c531f3fbc948224e780003f8ece2e2ac15589a83/scripts/kmiri-case.py
[user]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f501e08eda16bce4bb371c66f8e6599bd3ca399/user-programs/kmiri-user/src/lib.rs

[original-file]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f501e08eda16bce4bb371c66f8e6599bd3ca399/user-programs/redox/original.rs#L186-L211
[prepare]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/kmiri/prepare.py#L156-L158
[original-dup]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f501e08eda16bce4bb371c66f8e6599bd3ca399/user-programs/redox/original.rs#L216-L247
