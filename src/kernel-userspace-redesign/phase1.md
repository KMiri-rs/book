# Phase 1：多产物 MIR 装载与静态隔离
r[userspace-redesign.phase1.overview]

[路线图](../kernel-userspace-redesign.md#r-userspace-redesign.architecture.artifacts)的第一个原型用一个最小内核运行两个独立编译的用户映像。两者的 ELF 入口都是 `0x4000_0000`，都声明了 C 函数 `adjust` 和外部静态变量 `counter`。选择程序的依据是 ELF 的 GNU build ID。Redox 当前的 16 个已启用基线 ID（11 个手写用例 + 5 个 Phase 0 `c2rust` 试点）继续使用原入口。

## 编译和装载
r[userspace-redesign.phase1.loader]

`kmiri/dev/user-images/images.py` 将内核、可选共享依赖 crate（`dep` 子命令）和每个用户程序分别编译为含 MIR 的 `.rlib`。用户程序还从同一次编译得到目标文件，连同 `--dep` 指定的共享依赖目标文件经 `image.ld` 生成带符号表、`PT_LOAD` 和 `.note.gnu.build-id` 的 ELF。原型以 rustc 版本、编译参数、链接脚本、依赖源码与依赖目标文件计算 20 字节 ID，写入 ELF 和用户 crate 的静态 `KmiriImageDescriptor`。

`run` 只生成配置和合成根 `root.rs`，通过 `--extern` 与 `-L dependency=...` 让 KMiri 在同一个 `TyCtxt` 里解析所有产物。根从每个描述符读取 build ID 和入口函数并调用 `kern_miri_user_register`，随后把映像列表交给内核。每个 `[[user.binary]]` 需要 `name`、十六进制 `build_id`、`rlib_crate`、可选 `rlib_deps`（声明该映像链接的共享依赖 crate，例如未来的 `relibc`）和相对配置文件定位的 `elf_path`。配置加载时核对 ELF，注册时再核对 rlib 的 ID 和入口符号。注册器从 ELF 符号表和 rustc 导出元数据补全静态模板、TLS 偏移和外部符号表（共享依赖 crate 仅绑定实际链接进当前 ELF 的符号）。导出名 `__kmiri_img_<crate>_<symbol>` 在所属映像内按 `<symbol>` 查找；映像内未导出的 `extern "C"` 函数拒绝回退到内核导出，但允许 `core`（如 `CStr::from_ptr`）在无 libc 导出覆盖时回退到 Miri 内置的 OS 无关基础内存 shim（`memcpy`/`memset`/`memcmp`/`memchr`/`strlen`/`strnlen`）。

内核准备页表并切换到目标页表根，按目标上下文 `ctx` 绑定映像并步进（支持在一个内核线程/CPU 绑定 `ctx` 后由另一线程/CPU 首次步进）：

```rust,ignore
unsafe extern "Rust" {
    fn kern_miri_u_exec_bind(ctx: usize, id: *const u8, len: usize, load_bias: usize);
    fn kern_miri_user_step(ctx: usize, pos: *mut UserPosition, why: *mut UserEntry);
}
```

第一次 `user_step` 消耗 `ctx` 的待启动绑定，检查 `pos.pc == e_entry + load_bias`，将各段复制到内核预先映射的用户页并清零段尾，提前物化该映像的所有导出静态变量，再以 `pos.sp` 调用入口。后续恢复使用原流的停止标签，检查当前页表根是否与装载时一致。再次绑定并启动同一上下文时，会一并结束属于旧进程主体的全部同进程上下文并卸载旧实例。

解释器在 `src/shims/kmiri_user_flow/image.rs` 中按进程主流保存 `LoadedInstance`。同一映像的两个进程共享代码描述符，各自以页表根标识 `AddressSpaceId`。物化具名静态变量（含零大小 `static`、导出静态变量、惰性私有静态变量与共享依赖 crate 中的静态变量）时，解释器先为该实例保留地址和 `AllocId`，再用 rustc 初始化器重定位数据和函数指针，保留初始化位图、来源与只读属性（包括不可变 `#[thread_local]`）；对惰性物化的非 TLS 静态变量，若内核或用户代码在首次 MIR 访问前已修改过其物理字节，则会保留这些已修改字节并覆盖对应位置。TLS 使用 `pos.tls + ELF 符号偏移`（正向偏移约定，详见原型边界）。含指针的匿名常量按实例隔离缓存。上下文退出或 `exec` 卸载时，通过 `ended_thread_local` 绕过页表遍历直接回收全局与 TLS 分配（兼容高半区内核映射 `PML4[511]` 且不释放内核管理的物理页帧）。

## 定向复现
r[userspace-redesign.phase1.verification]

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
| 同入口双映像 | 单 CPU 交替运行；双 CPU 下由 CPU 0 绑定 `ctx 2`、CPU 1 步进 `beta`，并在 `alpha::program::common::switch_here` 强制切换，确认 CPU 1 的 `beta` 在 CPU 0 的 `alpha` 首次陷入前已完成首次陷入。 |
| 同映像双进程 | 两个 `alpha` 同时存活，`counter` 分别为 11 和 13，间接调用返回 21 和 23。内核通过用户地址读回对应值。另测零初始化、零大小 `static`、可变/不可变 TLS、`CStr::from_ptr`（`strlen` shim）、高半区 `PML4[511]` 映射下卸载、嵌套指针、同一上下文重新装载和非零偏移。 |
| 共享依赖 crate | `alpha` 与 `beta` 共同链接 `dep_lib`（`rlib_deps = ["dep_lib"]`），各自通过 Rust 调用与 C 符号调用递增 `dep_lib` 内的私有 `static mut`，确认进程间静态变量隔离；同时验证惰性私有静态变量在首次 MIR 访问前被内核写入后的字节保留，以及多线程同进程状态下 `exec` 一并清理同进程兄弟上下文。 |
| 独立重编译 | 分别替换一个用户程序并重新运行，比较内核和另一个用户 rlib 的修改时间与 SHA-256。 |
| UB 定位 | 越界读取和未初始化读取分别指向 `alpha_ub.rs:3`、`beta_ub.rs:3` 和各自的 MIR 栈帧。 |
| 拒绝错误绑定 | 替换 ELF、混用陈旧 rlib、从用户程序请求仅内核导出的 C 函数，均应失败。 |

## 原型边界
r[userspace-redesign.phase1.boundaries]

本次验证使用 x86-64 小端 ELF 和最小测试内核。ELF 提供布局和初始数据，外部调用由 MIR 解析，产物不用于宿主原生执行。内核需提前映射用户页，单个非零大小静态对象跨页时要求物理帧连续。当前原型的 `pos.tls` 约定为静态 TLS 数据块起始地址，解释器以 `pos.tls + st_value` 定位 TLS 变量；Phase 3 接入 Redox / `relibc` 时需在 x86-64 Variant II `Tcb` 布局（`tp` 指向 TCB、静态 TLS 位于负偏移）与内核传入的 `pos.tls` 基址之间统一换算约定。匿名常量、解释器栈和堆仍沿用解释器内存机制。通用缺页恢复、CoW 和 VMA 记账属于 Phase 2，Redox 与 `relibc` 的启动栈、服务接入及基线迁移留待后续阶段。
