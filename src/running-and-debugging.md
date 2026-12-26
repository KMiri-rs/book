# 运行与调试

## 选择工具链和入口

下面的命令从[聚合仓库][repo]根目录执行，假定已检出 `kmiri` 和所选内核，并已满足对应项目的构建依赖。使用[根目录固定的 nightly][toolchain]及其 rust-src、rustc-dev 和 llvm-tools-preview 组件。子项目可能覆盖工具链，在实际运行目录核对 `rustup show active-toolchain` 与 `rustc -Vv`。

使用本项目的 Miri fork。需要安装时，`(cd kmiri && ./miri install)` 会将解释器和 cargo-miri 安装到选中的工具链。星绽还需要配套 OSDK，可用[安装脚本][install]一起安装两者。确认实际使用的 `miri` 和 `cargo-miri` 来自这次构建。以下例子各自独立。

没有机器描述（`-Zkmiri-toml`）时 KMiri 没有页表，也没有设备，内核一般在启动初期就停下，所以下面每条命令都带着一份。

### 星绽测试内核

`tests/init` 使用[共用机器描述][asterinas]。进入 `miri_main` 后创建任务，观察新任务的打印以及 `yield_now` 返回后的输出。需要多核或特定设备的用例应使用自己的机器配置，参见[测试目标][make]。

```bash
(cd tests/init && OSDK_LOCAL_DEV=1 \
  MIRIFLAGS="-Zkmiri-toml=$PWD/../asterinas.toml -Zmiri-permissive-provenance -Zmiri-tree-borrows" \
  cargo osdk miri test)
```

### DragonOS

[运行脚本][dragon]构建 initramfs 并指定自定义 target、sysroot 和配置。下面选择单核路径，大约十分钟。正常时，最后一步系统调用让内核关机，退出码是 0。核对日志里各步系统调用及其结果，启动日志只能证明早期初始化已经执行。

```bash
(cd DragonOS && bash tools/kmiri/run.sh tools/kmiri/kmiri.toml)
```

### Tock

以下为[内核自测板][board]。Tock 目录里的 `rust-toolchain.toml` 会选中 Tock 自己的工具链，那里面是普通的 Miri，不认识 KMiri 的选项，所以要用 `RUSTUP_TOOLCHAIN` 指明装了 KMiri 的工具链。正常时先打印 `All tests finished.`，然后因为没有事件再能唤醒内核而以 `all started CPUs are halted` 结束，退出码是 1。带应用的测试用[应用测试板][tock-ci]，它的 `ci/ci.sh` 会准备应用镜像和步骤文件。

```bash
(cd tock/boards/configurations/kmiri/kmiri-test-kernel && \
  export RUSTUP_TOOLCHAIN=nightly-2026-11-16 && \
  MIRI_SYSROOT="$(rustc --print sysroot)" \
  MIRIFLAGS="-Zkmiri-toml=$PWD/kmiri.toml -Zmiri-permissive-provenance" \
  cargo miri run --release --target riscv64imac-unknown-none-elf)
```

### BlueOS

按 [BlueOS 说明][blueos]在 `blueos/` 完成一次 `./run.sh setup` 及 `./run.sh build`。从 `./run.sh list` 选取测试全名，设置 `TEST_NAME` 后执行单项测试。

```bash
(cd blueos && BLUEOS_MIRI_TEST_FILTER="--exact ${TEST_NAME:?}" ./run.sh test)
```

[测试脚本][runner]依据 UB 数量设置退出状态。另查日志内的用例名、`[       OK ]` 和 `end: done`，以免把零命中、panic、超时或 unsupported 当成通过。

## 如何读结果

- 同时记录源码提交、目标、机器描述、用户程序（源码或步骤文件）和实际参数。上述星绽命令启用 Tree Borrows，DragonOS 和 BlueOS 脚本默认传入 `-Zmiri-disable-stacked-borrows`，借用检查覆盖不同。区分内核断言失败、解释器 UB 报告、未建模操作与工具自身错误。
- 重放并发问题时分别记录 Miri 种子、`[smp]` 的 CPU 数量、seed 和 switch_rate，以及 `[irq]` 的 random_seed、计数单位和注入点。`[irq]` 下启用 `trace = true` 可检查登记与投递，`list_points` 可列出候选程序点，各项含义见[时间与中断注入](core-design/kernel-interface-semantics.md#r-ifs.config.irq)。
- 要换很多个种子、注入点或用户程序时，不用每次都从头启动内核，见[快照](core-design/kernel-interface-semantics.md#r-ifs.config.snapshot)。
- 无法进入内核时先检查 target、sysroot 和 `-Zkmiri-toml` 的绝对路径。裸机 `#![no_main]` 的入口解析见 [entry_fn][entry]。核对导出的 `miri_start` 是否为安全 Rust ABI，并检查固定符号与链接段是否匹配本次原生镜像。

## MIR Debugger

在现有解释器参数中追加 `--debugger`，保留原有机器配置和检查选项。用 `/` 搜索函数或源码行，`n` 单步，`c` 继续，`b` 回看已记录的快照。回看历史不会回滚解释器。Unix 下调试器把标准错误重定向到 [`miri_diagnostics.txt`][diagnostics]，重跑前保留需要的诊断。

[repo]: https://github.com/TongmingLAIC/KMiri-rs/tree/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5
[toolchain]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/rust-toolchain.toml
[install]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/tool/install_miri_osdk.sh
[asterinas]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/tests/asterinas.toml
[make]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/Makefile
[dragon]: https://github.com/KMiri-rs/DragonOS/blob/c8a99a8672de257f62671ee0f855b8ff2e4faeed/tools/kmiri/run.sh
[board]: https://github.com/KMiri-rs/tock/blob/a90f0ff04f4e991c08ce1ff6c2061712cb2c5066/boards/configurations/kmiri/kmiri-test-kernel/README.md
[blueos]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/blueos/README.md
[runner]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/blueos/run.sh
[entry]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/eval.rs
[diagnostics]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/bin/miri.rs
[tock-ci]: https://github.com/KMiri-rs/tock/blob/a90f0ff04f4e991c08ce1ff6c2061712cb2c5066/boards/configurations/kmiri/kmiri-test-ci/README.md
