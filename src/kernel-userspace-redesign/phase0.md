# Phase 0 适配记录：测例清单治理与 C 转译试点
r[userspace-redesign.phase0.overview]

本文记录[系统库与用户态测试重新设计](../kernel-userspace-redesign.md#r-userspace-redesign.roadmap)中 **Phase 0（测例清单治理与 C 转译试点）** 的工程实现、排障过程、端到端验证结果，以及试点期间在 `relibc` 中新暴露并修复的第 8 处真实未定义行为（UB）。

针对[现状评估](../core-design/kernel-userspace-review.md#r-kernel-userspace-review.bottlenecks)识别的“单测例横跨多处手工登记”与“手工翻译 C 测试吞吐见顶”两项前置瓶颈，Phase 0 在不动既有 11 个运行器基线的前提下，完成了全部验收红线：

| 验收项 | 核心产物 | 完成与验收状态 |
| --- | --- | --- |
| 声明式测例总表与全量对账 | `Redox/redox-os/scripts/sync_manifest.py`、`Redox/redox-os/tests/manifest.toml`、`user-programs/redox/generated_cases.rs` | 已对账 527 条独立记录与 `Sortix os-test` 6,088/2,171 套件分母；`sync_manifest.py --check --summary` 零漂移 |
| 消除多处手工登记与四态报告 | `Redox/redox-os/scripts/kmiri-case.py`、`Redox/kmiri.sh`、`Redox/build.rs`、`Redox/relibc/kmiri/prepare.py` | 增删测例仅需维护 `manifest.toml` 并重新生成；`result.json` 支持 `passed`/`failed`/`skipped`/`not-applicable` 与正交字段；`relibc/dlfcn` 验证不启动内核即输出 `not-applicable` |
| KMCP v1 快照分支派发协议 | `Redox/redox-os/scripts/snapshot_protocol.py`、`user-programs/kmiri-user/src/case_protocol.rs` | 宿主编码器与 `#![no_std]` `#![forbid(unsafe_code)]` 客体解析器双向往返校验通过（Rust 2/2 + Python 单测） |
| `clang + c2rust` 流水线与静态/动态分离审计 | `tool/kmiri-c2mir/gen_headers.py`、`tool/kmiri-c2mir/transpile.py`、`user-programs/redox/c2mir/static_bindings.json` | 5 个试点 C 测试零宿主头文件污染转译，全部 AST 分支外部 C 符号 100% 绑定至 `relibc::header::*`（`unbound = []`） |
| 5 个代表 C 试点端到端实测 | `string/strlen`、`stdio/sprintf`、`sys_mman/posix_madvise`、`sys_uio/basic`、`fcntl/fcntl` | 5 项全部通过两轮 KMiri 执行与 L1 审计，手写基线 `relibc/unistd/write` 回归通过；`fcntl/fcntl` 首次暴露并推动修复真实 UB #08 |

## 单一声明式测例总表与全量分母对账
r[userspace-redesign.phase0.manifest]

`Redox/redox-os/scripts/sync_manifest.py` 从各上游真实定义自动聚合清单并生成 `Redox/redox-os/tests/manifest.toml` 与 Rust 派发查询模块 `user-programs/redox/generated_cases.rs`：

- **动态扫描本地上游仓库**：调用 `make -s -C Redox/relibc/tests -f Makefile.kmiri.mk inventory` 提取 324 个二进制路径并按 `source` 去重为 316 项；扫描 `Redox/relibc/tests/**/*.c` 扣除已选与动态库辅助文件（`sharedlib.c`、`libfoo.c`、`libfoobar.c`）得到 29 项清单外 C 测试；扫描 `Redox/relibc/src/**/*.rs` 的非注释 `#[test]` 得到 64 项库内单测；扫描 `Redox/redoxfs/{src,tests}/**/*.rs` 的 `#[test]` 与 `#[pollster::test]` 得到 53 项测试；解析 `Redox/redox-os/recipes/tests/os-test-bins/recipe.toml` 的 `skips=(...)` 提取 5 项上游已知挂起跳过项。
- **固定提交核对外部套件**：记录 `ACID`（`7bac8bcf`）的 49 项测试与 10 项基准，以及 `Sortix os-test`（`a9a7b87c`）的 6,088 总数 / 3,917 编译与命名空间检查 / 2,171 运行时候选。

执行 `python3 Redox/redox-os/scripts/sync_manifest.py --check --summary` 核对后的全量账本如下：

| 套件 | 上游分母 / 追踪记录 | Phase 0 后状态分布 | 关键口径标记 |
| --- | ---: | --- | --- |
| `relibc` 默认清单 | 316（324 二进制；200 输出 + 116 退出） | **13 L1**（8 手写 + 5 `c2rust`）、**14 部分证据**、**6 `not-applicable`**、283 待接入 | `dlfcn`、`dlopen_scopes`、`link/dl-iterate-phdr`、`pthread/init_cpp`、`limits_cpp`、`includes` 保留分母并标 `not-applicable`；`relibc/math` 标 `backend_notes = "math_backend=openlibm-c ..."` |
| `relibc-extra` 清单外 C | 29 | 1 项两轮通过（`pthread/thread_fork`，`pending`）、28 待接入 | 单列统计，不计入 316 分母 |
| `relibc-unit` 库内 Rust 单测 | 64 | 64 待接入 | 独立统计，不与系统测试混算 |
| `ACID`（`7bac8bcf`） | 49 测试 + 10 基准 | **1 `raw-abi`**（`acid/efault`）、**3 `not-applicable`**、45 测试 + 10 基准待接入 | `avx2`、`direction_flag_int`、`rtsig_avx_preservation` 标 `not-applicable`（`inline-asm`）；10 项基准标明仅作功能与安全压力验证 |
| `Sortix os-test`（`a9a7b87c`） | 6,088 总计 / 2,171 运行时候选 | **1 L1**（`basic/time/clock_gettime`）、5 项配方 `skipped-upstream-hang`、2,165 待接入 | 追踪 6 条独立记录 + `[suites.os_test]` 分母元数据 |
| `RedoxFS` | 53 | 53 条 `#[test]`/`#[pollster::test]` 清点入表 | 其中 `tests/tests.rs` 的 7 项挂载测试标 `profile = "redox-std"` |
| **运行器已启用（`runner_enabled`）** | **16** | **11 项既有手写基线 + 5 项新增 `c2rust` 试点** | 既有 11 项保持原实现路径不变 |

每条记录均正交声明 `source_language`、`translation`（`none` / `handwritten-rust` / `c2rust`）、`actual_path`（`relibc` / `redox_syscall` / `none`）、`audit_level`（`L0`–`L3` / `raw-abi` / `pending` / `not-applicable`）、`evidence_state`、`profile`、`backend_notes` 与 `na_reason`。

在运行器侧，原分散在 **六处** 的硬编码配置全部收拢至 `manifest.toml`：

1. `Redox/redox-os/scripts/kmiri-case.py` 动态加载 `manifest.toml` 生成 `cases`/`paths`/`forbidden_paths`/`operations`/`secondary_operations`，并新增 `--shell-env <CASE>` 子模式向 `kmiri.sh` 输出壳层变量；
2. `Redox/kmiri.sh` 改为 `eval "$(python3 -B redox-os/scripts/kmiri-case.py --shell-env "$REDOX_KMIRI_CASE")"`，仅对非清单内核夹具（`console`、`scheme/*`、`relibc/pthread/main_fork`、`relibc/unistd/fork`）保留静态分支；
3. `Redox/build.rs` 接收 `kmiri.sh` 导出的 `REDOX_KMIRI_LIVE=1` 启用 `cfg(kmiri_service)`，不再维护在线 RedoxFS 用例白名单；
4. `user-programs/redox/{console.rs,ipc.rs,original.rs}` 通过 `generated_cases.rs` 派发 `c2mir` 用例与 `live`/`client_count`/`threaded`/`library_fork` 属性；
5. `Redox/relibc/kmiri/prepare.py` 直接读取 `manifest.toml` 中所有 `runner_enabled` 项的 `required_entries` 与 `forbidden_entries` 幂等插桩，无需再手工同步函数白名单。

> **实现要点：上下文槽数与在线 scheme 客户端数的区分。** `console.rs::client_count()` 表示内核需要预留的用户上下文槽数（例如 `relibc/pthread/thread_fork` 为 `16`、`relibc/unistd/pipe` 为 `1`），而 `kmiri.sh` 后置检查统计的是 `Redox scheme client runnable` 行数（仅在启用在线 RedoxFS 时为 `1`，`fork`/线程用例为 `0`）。`--shell-env` 因此显式区分输出 `MANIFEST_SCHEME_CLIENTS`（`live` 为真时为 `1`，否则为 `0`），避免两类计数混用。

## C→Rust 转译与静态/动态分离审计流水线
r[userspace-redesign.phase0.c2mir]

`tool/kmiri-c2mir/` 实现了从上游 C 测试到多入口 Rust MIR 模块的自动化流水线：

```mermaid
flowchart LR
    Headers["Redox/relibc 源码与 include<br/>gen_headers.py 合成纯净 Redox C 头"]
    Clang["clang -std=c11 -nostdinc<br/>-fsyntax-only 语法与 Redox ABI 校验"]
    C2Rust["c2rust transpile<br/>--emit-no-std --emit-modules --fail-on-error"]
    StaticAudit["静态符号审计器<br/>扫描全部 AST 分支 extern C<br/>核对 relibc/src/header/**"]
    Emit["user-programs/redox/c2mir/<br/>*.rs + mod.rs + static_bindings.json"]
    DynAudit["KMiri 两轮动态审计<br/>required / forbidden 入口<br/>主次 syscall + 逐字节 stdout"]

    Headers --> Clang --> C2Rust --> StaticAudit --> Emit --> DynAudit
```

试点中敲定了五项关键工程边界：

1. **零宿主头文件污染的 Redox C 头文件合成（`gen_headers.py`）**：直接从 `Redox/relibc/include/` 与 `Redox/relibc/src/header/*/{mod.rs,redox.rs,constants.rs}` 提取常量与结构体定义，配合 `clang -nostdinc -U__linux__ -U__GLIBC__ -D__redox__=1` 隔绝宿主 Linux `/usr/include`。保留 Redox 与 Linux 不同的 ABI 细节，包括 `O_RDONLY = 0x0001_0000`、`O_WRONLY = 0x0002_0000`、`O_CREAT = 0x0200_0000`、`O_TRUNC = 0x0400_0000`、`FD_CLOEXEC = 0x0100_0000`、`mode_t = c_int`、`off_t = c_longlong`，以及 `relibc` 特有的 4 参数 `__assert_fail(func, file, line, cond)` 顺序。
2. **`test_helpers.h` 中 C11 `_Generic` 的无侵入临时覆盖**：`c2rust 0.22.1` 遇到 `test_helpers.h` 的 `UNEXP_IF` 宏中的 `_Generic(...)` 会崩溃。`transpile.py` 不修改上游 C 源码，仅在 `/home/zjp/tmp/agents/kmiri-c2mir/src/` 暂存副本中 `#include "test_helpers.h"` 之后插入等价宏覆盖，完整保留条件判断、`fprintf(stderr, ...)` 与 `_exit(EXIT_FAILURE)` 语义，并用 `#line 1 "<rel>"` 保留上游文件名与行号。
3. **`#![no_std]` 与可变参数直接绑定**：剥离 `c2rust` 生成的 `pub fn main() { unsafe { ::std::process::exit(main_0() as i32) } }` 包装并暴露 `pub fn run() -> c_int`；由于 `size_t` 已映射为 `usize`，`printf`、`fprintf`、`sprintf`、`snprintf`、`open`、`fcntl` 均直接以 `use relibc::header::...` 绑定真实可变参数入口；对 `struct iovec` 等跨边界结构，生成编译期 `const { assert!(size_of == ... && align_of == ...); }` 断言。
4. **构建期全分支静态符号审计（`static_bindings.json`）**：在重写 `extern "C"` 块前，记录模块全部控制流分支（包括正常执行不会命中的错误处理 `if` 分支）引用的外部符号，对照 `Redox/relibc/src/header/**` 导出的真实 `#[unsafe(no_mangle)]` 函数与静态变量逐一校验，只要存在任一未绑定符号（`unbound != []`）即直接报错失败。
5. **运行期按输入动态路径审计**：`kmiri-case.py` 在原有的 `required_entries` 与主系统调用计数基础上，新增 `forbidden_entries`（如 `unistd::_exit`、`assert::__assert_fail`、`stdio::fprintf`、`stdio::puts` 在正常通过路径中禁止命中）与 `secondary_syscall` 计数检查（如 `posix_madvise` 同时要求 `SYS_FMAP` 与 `SYS_FUNMAP`、`fcntl/fcntl` 同时要求 `SYS_DUP_INTO` 与 `SYS_OPENAT_INTO2`、`sys_uio/basic` 同时要求 `SYS_WRITE` 与 `SYS_READ`），并要求 `result.json` 中 `static_symbol_check.passed == true` 且 `unbound == []`。

## KMCP v1 快照分支派发协议
r[userspace-redesign.phase0.protocol]

为后续 Phase 4 的 `kmiri-testd` 与宿主快照分支派发预先定型了版本化二进制线协议 **KMCP v1**（`kern_miri_u_next_case(buf, cap)` 载荷），由宿主编码器 `Redox/redox-os/scripts/snapshot_protocol.py` 与客体解析器 `user-programs/kmiri-user/src/case_protocol.rs` 共同实现：

- **定长 28 字节小端头部（`<4sHHHHIIQ`）**：`magic = b"KMCP"`、`version = 1`、`rounds`（`u16`）、`flags`（`u16`）、`reserved`（`u16`）、`umask`（`u32`）、`total_len`（`u32`）、`checksum`（变长载荷体 64 位 FNV-1a）。
- **变长载荷体**：按顺序编码 `case_id`、`profile`、`cwd`、`stdin`、`argv[]`、`envp[]` 与 `fixtures[]`（支持 `dir` / `file` / `symlink` 类型、权限位、路径与内容字节）。
- **客体零分配安全解析**：`case_protocol.rs` 在 `#![no_std]` 与 `#![forbid(unsafe_code)]` 约束下提供零拷贝 `CasePayload::parse` 与迭代器，校验魔数、版本、边界截断与校验和，通过独立 Rust 单测（`2 passed; 0 failed`）与 Python `unittest` 往返校验。

## 适配排障记录与新发现的未定义行为（UB #08）
r[userspace-redesign.phase0.adaptation]

五个 `c2rust` 试点首次把真实 C 测试宏、标准错误流、`strerror`、未显式关闭描述符与可变参数 `fcntl` 引入 KMiri，联调过程中定位并解决了四处适配层问题与一处真实 `relibc` UB：

1. **`stderr` 与 `STRERROR_BUF` 的每进程隔离及退出刷新**：`prepare.py` 此前仅把 `stdout` 迁为 `#[thread_local]`，`c2rust` 测试的 `ERROR_IF` 分支静态引用了 `stderr` 与 `strerror`（内部使用静态 `STRERROR_BUF`）。现同步将 `stderr` 与 `STRERROR_BUF` 设为 `#[thread_local]`，并在 `original::run_c2mir_case` 返回前显式 `fflush(stdout)` 与 `fflush(stderr)`，同时保持 `threads.py` 对 `stdout` 的补丁匹配兼容。
2. **退出时未显式关闭 POSIX 描述符的清理（`close_open_posix_fds`）**：上游 `tests/fcntl/fcntl.c` 在首个作用域调用 `creat("fcntl.out", 0777)` 后故意不关闭 `fd = 3`，依赖进程退出时由内核回收；而在 KMiri 在线 RedoxFS 模式下，文件系统服务端需等客户端关闭全部已打开资源及 `root` 后才退出。为此在 `Redox/relibc/kmiri/runtime.rs` 新增 `close_open_posix_fds()`，先锁表收集 `3 <= fd < UPPER_FDTBL_TAG` 的已占槽位、**释放锁后**调用 `redox_rt::sys::close_raw(fd)` 回收，既避免自死锁、又不产生伪造的 `[relibc] unistd::close` 审计标记。
3. **非多线程下 `posix_exit` 拦截与 `-D unused-imports`**：非多线程模式没有 `procmgr`，若 C 测试失败分支调用 `_exit(EXIT_FAILURE)` 会在 `this_proc_call` 处异常。`prepare.py` 在非多线程分支将 `posix_exit` 替换为 `panic!("relibc _exit({status})")` 并引用 `(EINTR, EAGAIN)` 满足 `-D unused-imports`，确保任何失败断言均立即中止运行。
4. **`Redox/build.rs` 隐藏白名单导致 `duplicate lang item panic_impl`**：首次运行在线 RedoxFS 试点 `relibc/fcntl/fcntl` 时，编译报错 `found duplicate lang item panic_impl`（`redoxfs` 的 `std` 特性带入 `libstd` 的 panic handler，但内核因未开启 `cfg(kmiri_service)` 也定义了 `panic_handler`）。根因是 `Redox/build.rs` 中存在第六处硬编码在线用例白名单。改为由 `kmiri.sh` 导出 `REDOX_KMIRI_LIVE=1` 并在 `Redox/build.rs` 中据此发射 `cargo:rustc-cfg=kmiri_service`，彻底解除该耦合。

### 新暴露的真实 UB（#08）：relibc `fcntl` 可变参数按 `u64` 读取 `int`
r[userspace-redesign.phase0.ub08]

解决上述编译问题后，`relibc/fcntl/fcntl` 在线创建并打开 `fcntl.out`（`fd = 3`、`fd = 4`），执行到上游第 26 行 `fcntl(newfd, F_DUPFD, 0)` 时，KMiri 立即报告未定义行为：

```text
[relibc] fcntl::fcntl
error: user program error: va_arg type mismatch: requested `u64` is incompatible with next argument of type `i32`
   --> relibc/src/header/fcntl/mod.rs:124:53
```

<details><summary>展开完整原始诊断</summary>

```text
{{#include ../appendix/redox-ub/08.txt}}
```

</details>

- **根因分析**：`Redox/relibc/src/header/fcntl/mod.rs` 原实现将 `F_DUPFD`、`F_DUPFD_CLOEXEC`、`F_SETFD`、`F_SETFL` 与 6 个文件锁命令合并在同一个分支中，一律调用 `__valist.next_arg::<c_ulonglong>()`（64 位 `u64`）。按 POSIX `<fcntl.h>` 约定，前四个描述符/标志命令的第三个可变参数类型为 `int`（32 位 `i32`），六个锁命令为 `struct flock *` 指针。调用方传入 32 位 `int` 而被调方按 64 位 `u64` 提取，既违反 C11/Rust `va_arg` 类型契约，也可能在寄存器/栈槽高 32 位读入未初始化脏位（而在 32 位架构下按 `u64` 读 `*mut flock` 同样错宽）。此前手写的 `relibc/unistd/dup` 绕开了 C 可变参数入口直接走 `unistd::dup` → `Sys::fcntl`，未能触发该路径；`c2rust` 保留原始 C 调用签名后首次暴露此缺陷。
- **最小复现 PoC**：在聚合仓库的 KMiri（`nightly-2026-11-16`、`target/release/miri -Zmiri-seed=0 -Zmiri-tree-borrows -Zmiri-permissive-provenance`）下运行以下片段，即在第 2 行复现相同的 `va_arg type mismatch: requested u64 is incompatible with next argument of type i32` 错误：

```rust,ignore
unsafe extern "C" fn fcntl_like(_fd: i32, mut args: ...) -> u64 {
    unsafe { args.next_arg::<u64>() }
}

fn main() {
    unsafe { fcntl_like(4, 0i32) };
}
```

- **修复与复测**：独立提交 `relibc` `c6e1d694` 按命令分别读取 POSIX 约定类型——对 `F_DUPFD | F_SETFD | F_SETFL | F_DUPFD_CLOEXEC` 调用 `__valist.next_arg::<c_int>() as u32 as c_ulonglong`，对 `F_GETLK | F_SETLK | F_SETLKW | F_OFD_GETLK | F_OFD_SETLK | F_OFD_SETLKW` 调用 `__valist.next_arg::<*mut flock>() as usize as c_ulonglong`，其余命令仍取 `0`。修复后 `relibc/fcntl/fcntl` 在线 RedoxFS 两轮通过。该案同时归档至[适配期间的未定义行为](../appendix/redox.md#r-redox.ub.fcntl-vaarg)。

## 试点验证结果、账本更新与分支暂存说明
r[userspace-redesign.phase0.results]

以下 7 项定向端到端运行均在 `Redox` 目录下串行执行（使用预构建 `MIRI=../kmiri/target/release/miri` 与 `--libc original`），全部通过：

| 用例 ID | 翻译方式 | 静态绑定符号 | 两轮主/次系统调用与输出校验 | 禁入入口命中 | 最终状态与等级 |
| --- | --- | ---: | --- | --- | --- |
| `relibc/string/strlen` | `c2rust` | 10 / 10 | 两轮各 9 次 `SYS_WRITE`，逐字节匹配 `strlen.stdout` | `puts`、`_exit` 均为 0 | `passed` / `L1` |
| `relibc/stdio/sprintf` | `c2rust` | 10 / 10 | 两轮各 1 次 `SYS_WRITE`，逐字节匹配 `sprintf.stdout` | `printf`、`_exit` 均为 0 | `passed` / `L1` |
| `relibc/sys_mman/posix_madvise` | `c2rust` | 5 / 5 | 两轮均通过 `SYS_FMAP` + `SYS_FUNMAP` 及 5 有效 / 5 `EINVAL` 断言 | `__assert_fail` 为 0 | `passed` / `L1`（由部分证据升级） |
| `relibc/sys_uio/basic` | `c2rust` | 7 / 7 | 两轮均通过 `pipe` + 3 段 `iovec` `writev`/`readv` + 4 项 `errno == EINVAL` | `__assert_fail` 为 0 | `passed` / `L1` |
| `relibc/fcntl/fcntl` | `c2rust` | 10 / 10 | 在线 RedoxFS 两轮通过 `SYS_OPENAT_INTO2`(≥2) + `SYS_DUP_INTO`(1)，逐字节匹配 `fcntl.stdout` | `fprintf`、`_exit` 均为 0 | `passed` / `L1`（修复 UB #08 后） |
| `relibc/unistd/write` | `handwritten-rust` | — | 既有基线两轮回归，`Hello World!\n` 与 `EBADF` 路径不变 | — | `passed` / `L1` |
| `relibc/dlfcn` | `none` | — | 不启动内核编译，直接按清单分流输出 `na_reason` | — | `not-applicable` |

**跨套件计数变化**：`relibc` 默认清单 316 项由原先 `8 L1 + 15 部分证据 + 293 待接入` 更新为 **`13 L1（8 项手写 Rust + 5 项 c2rust）+ 14 部分证据 + 6 not-applicable + 283 待接入`**；跨套件 L1 达 **14 项**，`auto-test` 2,536 项运行时候选通过数由 10 项（0.394%）升至 **15 项（0.591%）**；累计暴露并修复的独立根因 UB 由 7 处增至 **8 处**（运行时 7 处、编译期 1 处）。

**对应仓库提交与临时共存边界**：

| 仓库 | 分支 / PR | 关键提交与依赖说明 |
| --- | --- | --- |
| `KMiri-rs/redox-os` | `phase0/test-manifest` · [PR #2](https://github.com/KMiri-rs/redox-os/pull/2) | `f4a42457b`：声明式 `manifest.toml`、同步器、四态运行器与 KMCP v1 编码器 |
| `KMiri-rs/relibc` | `phase0/c2rust-pilots` · [PR #2](https://github.com/KMiri-rs/relibc/pull/2) | `176ead91`（清单驱动插桩与 `c2rust` 退出清理）+ 独立 UB 修复 `c6e1d694`（`fcntl` 可变参数类型修复）；前期 15 项未推提交已先行合入 `kmiri` 基线 |
| `KMiri-rs/Redox` | `phase0/manifest-runner` · [PR #6](https://github.com/KMiri-rs/Redox/pull/6) | `3c9d5ff4`（`kmiri.sh`/`build.rs` 清单与 `REDOX_KMIRI_LIVE` 解耦）+ 子模块更新 `e0f22389`、`61ad751b`（依赖前两个 PR） |
| `TongmingLAIC/KMiri-rs` | `integrate/redox-kmiri` | `63c0d87`（`tool/kmiri-c2mir`、`c2mir` 5 试点、`generated_cases.rs`、`case_protocol.rs`）+ `bc1fe87`（更新 `Redox` 指针） |

> **TODO / 后续清理边界**：Phase 0 刻意保留了旧的用户态静态链接路径（`console.rs`/`original.rs`/`ipc.rs` 既有入口、`prepare.py` 构建期补丁与 `cfg(kmiri_service)`），以保证 11 项基线零回归。上述过渡代码将在 Phase 1–3 完成多产物 MIR 装载、页表支撑用户内存与正式 `relibc` `arch/kmiri` 迁移对齐后统一清理，再合入各仓库默认分支。

**复现命令（定向检查，不含全量套件）**：

```sh
# 1. 运行器单测、清单一致性与转译静态符号审计
python3 -m unittest Redox/redox-os/scripts/test_kmiri_case.py
python3 Redox/redox-os/scripts/sync_manifest.py --check --summary
python3 tool/kmiri-c2mir/transpile.py --check
rustc --edition=2021 --test user-programs/kmiri-user/src/case_protocol.rs \
    -o "$HOME/tmp/agents/test_case_protocol" && "$HOME/tmp/agents/test_case_protocol"

# 2. 串行复测任一试点或 not-applicable 分流（在 Redox 目录下执行）
cd Redox
export MIRI="$(realpath ../kmiri/target/release/miri)"
python3 redox-os/scripts/kmiri-case.py relibc/fcntl/fcntl "$HOME/tmp/agents/recheck-fcntl" --libc original
python3 redox-os/scripts/kmiri-case.py relibc/dlfcn "$HOME/tmp/agents/recheck-dlfcn" --libc original
```
