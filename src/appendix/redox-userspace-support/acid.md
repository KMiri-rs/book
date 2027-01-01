# Redox 的 ACID 用户态测试
r[redox.user.acid]

ACID 是 Redox 的 Rust 用户态系统测试、压力测试和基准测试套件。当前 KMiri 已验证其中 **1 个等价场景，直接运行的上游测试原件为 0 个**。近期优先按 relibc 的 C 测例编写 Rust 等价入口，ACID 用于规划后续原始 Rust 程序的接入。

## 测例从哪里来
r[redox.user.acid.inventory]

Redox 的[源码配方][recipe]从外部仓库取得 ACID，将源码安装到 `/usr/share/acid`，并生成运行 `cargo test` 的脚本。[预编译配方][bins]使用同一来源，通过 Cargo 构建。当前工作区没有单独的 `Redox/acid` 子模块。[KMiri 单项运行器][runner]记录了用于对照的上游提交和测试 ID。

按 [ACID 7bac8bcf 的注册表][registry]，在 x86-64 Redox 配置下，`tests` 有 **49** 个不同名称，`benches` 有 **10** 个。合计 59 个注册入口。下表按源码顺序分组，组合入口如 `fdtbl` 只算一次。注释掉的注册项和源码配方单独发现的 Cargo 测试不计入这里的分母。

| 测试分组 | 数量 | 注册名称 |
| --- | ---: | --- |
| 架构与线程 | 6 | `avx2`、`channel`、`sleep_granularity`、`context_switch`、`thread_spawn`、`tls` |
| 内存、管道和 scheme | 16 | `cross_scheme_link`、`efault`、`direction_flag_int`、`pipe`、`scheme_data_leak_proc`、`scheme_data_leak_thread`、`libc_call`、`clone_grant_using_fmap`、`clone_grant_using_fmap_lazy`、`anonymous_map_shared`、`file_mmap`、`mmap_delay`、`redoxfs_range_bookkeeping`、`filetable_leak`、`scheme_call`、`scheme_relpathat` |
| fork 与 exec | 4 | `fork_tree_bench`、`fork_serial_bench`、`fork_exec_serial_bench`、`fork_exec_tree_bench` |
| 进程组、等待与信号 | 18 | `stop_orphan_pgrp`、`setpgid`、`setsid`、`reparenting`、`waitpid_setpgid_echild`、`thread_reap`、`orphan_exit_sighup`、`orphan_exit_sighup_session`、`wcontinued_sigcont_catching`、`using_signal_hook`、`waitpid_esrch`、`waitpid_status_discard`、`waitpid_transitive_queue`、`pgrp_lifetime`、`waitpid_eintr`、`raise_correct_sig_group`、`sigkill_fail_code`、`rtsig_avx_preservation` |
| Unix 域套接字和文件表 | 5 | `uds_dgram`、`uds_stream`、`uds_dgram_msghdr`、`uds_stream_msghdr`、`fdtbl` |

10 个基准入口为 `getppid_bench`、`simple_file_io_bench`、`open_close_bench`、`ipc_latency`、`ipc_latency_single`、`ipc_latency_simultaneous`、`heavy_forking`、`invalid_syscall`、`pgtbl_populate_bench`、`perf_ctr_meta_test`。

统计时按注册表区分。上游把四个名称以 `_bench` 结尾的 fork 测例放在 `tests`，把 `heavy_forking` 放在 `benches`。所以 `efault` 的等价覆盖率是 1/49，约 2.04%。这项统计不代表已经运行了整个 ACID 二进制程序。

## 已适配的 efault 检查了什么
r[redox.user.acid.efault]

[上游函数][efault]把一个无效写缓冲区作为整数传给内核。下面两行也保留在 [KMiri 的 Rust 入口][translated]中。

```rust,ignore
let ret = unsafe { syscall::syscall3(syscall::SYS_WRITE, 1, 0xdeadbeef, 0xfeedface) };
assert_eq!(ret, Err(syscall::Error::new(syscall::EFAULT)));
```

测试先准备可用的 fd 1，避免因描述符无效提前返回。随后[传输层][raw]把地址 `0xdeadbeef` 和长度 `0xfeedface` 原样交给内核。若在用户侧先把无效地址构造成 Rust 切片，就会在内核检查前引入无效引用，改变测试要验证的行为。

在聚合仓库的 `Redox` 目录，使用已构建的 KMiri 单独复现。

```sh
export MIRI="$(realpath ../kmiri/target/release/miri)"
out=$(mktemp -d)
python3 redox-os/scripts/kmiri-case.py acid/efault "$out/efault" --libc original
```

核对 `console.log` 中的 `[user-abi] syscall::syscall3`、原始参数和同一执行流返回的 `-14`。再核对 `result.json` 中的 `actual_path = redox_syscall`、`audit_level = raw-abi` 和 `status = passed`。这里的 `--libc original` 选择上游所用的接口，`efault` 绕过了 relibc 的 `unistd::write`。该场景单列，不计入 relibc 的 L1 翻译数。

## 为什么先用 relibc 的 C 测例验证 fork
r[redox.user.acid.fork]

[阶段 3](../redox-userspace-support.md#r-redox.user.libc.integration) 的目标是让 KMiri 解释实际的 relibc 实现。近期以 C 程序的输入、分支和断言为规范，由 KMiri 解释 Rust 等价入口。这样可以逐项验证进程复制，而不必同时接入整个 ACID 运行环境。

| 用例 | 要验证的行为 | 当前状态 |
| --- | --- | --- |
| relibc [`unistd/pipe.c`][pipe] | 父子各关闭一端，子写父读，检查 12 字节消息 | [单线程 Rust 翻译](fork.md#r-redox.user.fork.example)已通过。父子从同一个 fork 调用点返回，额外检查 EOF 和页隔离。 |
| relibc [`pthread/thread_fork.c`][thread-fork] | 4 个线程各循环 3 次，调用 fork，子进程退出，父端等待，最后汇合线程 | [Rust 翻译已通过两轮](fork.md#r-redox.user.fork.worker.futex)，共回收 24 个子进程，等级待审。 |
| ACID [`fork_serial_bench`][proc] | 非 exec 版本循环 1024 次，调用 `libc::fork`，子进程调用 `std::process::exit`，父端调用 `libc::waitpid` | 尚未运行原始入口。缩小循环次数只适合调试，不能计为上游原件通过。 |
| ACID [`pipe`][acid-pipe] | 用 `libredox` 取得管道端点，线程配合屏障检查管道饱和与短写 | 尚未适配。这个同名测试不由 relibc 的管道用例覆盖。 |

## 直接运行 ACID 还需要哪些支持
r[redox.user.acid.native]

1. **确认符号实际落到哪里。** ACID 使用的 Rust `libc` crate 提供外部函数声明。以 `libc::fork()` 为例，需要确认调用进入 Redox 的 relibc 实现。现有测试通过 Rust 模块路径直接调用库函数，尚不能据此证明外部符号已解析到同一实现。
2. **恢复普通 Rust 调用栈。** [进程测试][proc]在 `fork()` 返回后按 PID 分支。[单线程栈与私有分配继承](fork.md#r-redox.user.fork.stack)已通过嵌套调用验证。多线程用例已验证引导服务上的正 PID 等待和退出。ACID 的标准库退出和外部 waitpid 符号路径仍需验证。带 exec 的入口还依赖可执行文件和进程映像替换。
3. **按调用路径取证。** 对使用 `std::thread`、`nix`、`libredox` 或直接使用 syscall 的入口，分别核对实际后端。记录是否执行了上游入口、辅助函数、循环和断言，区分原件、等价翻译和缩小规模的调试场景。后续统计沿用[上游 ID 去重规则](../redox.md#r-redox.coverage.system)。

[recipe]: https://github.com/KMiri-rs/redox-os/blob/21b126b9c29e3122cab2be4b4f4b983fd7b0242d/recipes/tests/acid/recipe.toml
[bins]: https://github.com/KMiri-rs/redox-os/blob/21b126b9c29e3122cab2be4b4f4b983fd7b0242d/recipes/tests/acid-bins/recipe.toml
[runner]: https://github.com/KMiri-rs/redox-os/blob/c531f3fbc948224e780003f8ece2e2ac15589a83/scripts/kmiri-case.py
[registry]: https://github.com/redox-os/acid/blob/7bac8bcf0f4022f5de4b9ab0cd6dcd306d464f2e/src/main.rs#L53-L159
[efault]: https://github.com/redox-os/acid/blob/7bac8bcf0f4022f5de4b9ab0cd6dcd306d464f2e/src/memory.rs#L512-L515
[translated]: https://github.com/TongmingLAIC/KMiri-rs/blob/3f6c5ce2c3cd9573019af15016c75a10eeabe6f3/user-programs/redox/original.rs#L39-L46
[raw]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/kmiri/transport.rs#L110-L129
[pipe]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/tests/unistd/pipe.c
[thread-fork]: https://github.com/KMiri-rs/relibc/blob/1532f31098e40a63371868f35c8271b3f5318b67/tests/pthread/thread_fork.c
[proc]: https://github.com/redox-os/acid/blob/7bac8bcf0f4022f5de4b9ab0cd6dcd306d464f2e/src/proc.rs#L22-L91
[acid-pipe]: https://github.com/redox-os/acid/blob/7bac8bcf0f4022f5de4b9ab0cd6dcd306d464f2e/src/memory.rs#L287-L311
