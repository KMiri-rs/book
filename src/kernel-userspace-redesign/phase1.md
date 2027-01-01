# Phase 1：多产物 MIR 装载与静态隔离
r[userspace-redesign.phase1.overview]

[路线图](../kernel-userspace-redesign.md#r-userspace-redesign.architecture.artifacts)的第一个原型用一个最小内核运行两个独立编译的用户映像。两者的 ELF 入口都是 `0x4000_0000`，都声明了 C 函数 `adjust` 和外部静态变量 `counter`。选择程序的依据是 ELF 的 GNU build ID。Redox 的 11 个基线 ID 继续使用原入口。

## 编译和装载

`kmiri/dev/user-images/images.py` 将内核和每个用户程序分别编译为含 MIR 的 `.rlib`。用户程序还从同一次编译得到目标文件，经 `image.ld` 生成带符号表、`PT_LOAD` 和 `.note.gnu.build-id` 的 ELF。原型以 rustc 版本、编译参数、链接脚本和依赖文件内容计算 20 字节 ID，写入 ELF 和用户 crate 的静态 `KmiriImageDescriptor`。

`run` 只生成配置和合成根 `root.rs`，通过 `--extern` 让 KMiri 在同一个 `TyCtxt` 里解析所有产物。根从每个描述符读取 build ID 和入口函数并调用 `kern_miri_user_register`，随后把映像列表交给内核。每个 `[[user.binary]]` 需要 `name`、十六进制 `build_id`、`rlib_crate` 和相对配置文件定位的 `elf_path`。配置加载时核对 ELF，注册时再核对 rlib 的 ID 和入口符号。注册器从 ELF 符号表和 rustc 导出元数据补全静态模板、TLS 偏移和外部符号表。导出名 `__kmiri_img_<crate>_<symbol>` 在所属映像内按 `<symbol>` 查找。

内核准备页表并切换到目标页表根，在同一内核线程调用以下两个接口。

```rust,ignore
unsafe extern "Rust" {
    fn kern_miri_u_exec_bind(id: *const u8, len: usize, load_bias: usize);
    fn kern_miri_user_step(ctx: usize, pos: *mut UserPosition, why: *mut UserEntry);
}
```

第一次 `user_step` 消耗绑定，检查 `pos.pc == e_entry + load_bias`，将各段复制到内核预先映射的用户页并清零段尾，再以 `pos.sp` 调用入口。后续恢复使用原流的停止标签，检查当前页表根是否与装载时一致。再次绑定并启动同一上下文会替换旧实例。

解释器在 `src/shims/kmiri_user_flow/image.rs` 中按进程主流保存 `LoadedInstance`。同一映像的两个进程共享代码描述符，各自以页表根标识 `AddressSpaceId`。首次求值具名静态变量时，解释器先为该实例保留地址和 `AllocId`，再用 rustc 初始化器重定位数据和函数指针，保留初始化位图、来源与只读属性。TLS 使用 `pos.tls + ELF 符号偏移`。含指针的匿名常量按实例隔离缓存。最后一个上下文结束时释放实例，页帧仍由内核管理。

## 定向复现

使用仓库固定的 Rust 工具链、对应的 Miri sysroot 和 GNU ld。在聚合仓库下执行以下命令。运行器默认使用 `kmiri/target/debug/miri` 与 `~/.cache/miri/<工具链名>`，可通过 `MIRI` 和 `MIRI_SYSROOT` 覆盖。

```sh
cd kmiri
cargo build --bin miri
python3 dev/user-images/test_images.py -v
```

也可以手动拆开构建，修改 `alpha` 后只重复它的 `image` 命令和最后的 `run`。

```sh
out="$HOME/tmp/agents/kmiri-images"
src=tests/pass/kmiri/auxiliary/images
python3 dev/user-images/images.py --out "$out" kernel "$src/kernel.rs"
python3 dev/user-images/images.py --out "$out" image alpha "$src/alpha.rs"
python3 dev/user-images/images.py --out "$out" image beta "$src/beta.rs"
python3 dev/user-images/images.py --out "$out" run "$src/machine.toml" alpha beta
```

| 验收项 | 定向测试的断言 |
| --- | --- |
| 同入口双映像 | 单 CPU 交替运行，双 CPU 在 `alpha::program::common::switch_here` 强制切换，确认 CPU 1 的 `beta` 在 CPU 0 的 `alpha` 首次陷入前已完成首次陷入。 |
| 同映像双进程 | 两个 `alpha` 同时存活，`counter` 分别为 11 和 13，间接调用返回 21 和 23。内核通过用户地址读回对应值。另测零初始化、TLS、嵌套指针、同一上下文重新装载和非零偏移。 |
| 独立重编译 | 分别替换一个用户程序并重新运行，比较内核和另一个用户 rlib 的修改时间与 SHA-256。 |
| UB 定位 | 越界读取和未初始化读取分别指向 `alpha_ub.rs:3`、`beta_ub.rs:3` 和各自的 MIR 栈帧。 |
| 拒绝错误绑定 | 替换 ELF、混用陈旧 rlib、从用户程序请求仅内核导出的 C 函数，均应失败。 |

## 原型边界

本次验证使用 x86-64 小端 ELF 和最小测试内核。ELF 提供布局和初始数据，外部调用由 MIR 解析，产物不用于宿主原生执行。每个用户 crate 自含其具名静态变量和 C 导出。内核需提前映射用户页，单个静态对象跨页时要求物理帧连续。匿名常量、解释器栈和堆仍沿用解释器内存机制。通用缺页恢复、CoW 和 VMA 记账属于 Phase 2，Redox 与 `relibc` 的启动栈、服务接入及基线迁移留待后续阶段。
