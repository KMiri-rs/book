# Asterinas 内核内存分配的 KMiri 建模

本文以 Asterinas 为主线，说明 KMiri 如何解释物理页与内核堆对象的分配、释放和复用；随后对照 BlueOS 和 Tock 的接入方式。重点是不同内核的分配器边界如何映射成 KMiri/Miri 可检查的对象生命周期，而不是假设所有内核使用相同的 allocator 或页表模型。

本文中的 Asterinas、BlueOS、Tock 实现位置均用固定 commit 的 GitHub 链接引用。KMiri 解释器源码链接固定到 `adf3e0f9ad90c0fa051d63790d0e2de65526bd24`；各内核链接固定到下方列出的对应接入分支提交。普通硬件构建不执行 KMiri shim；这些对接只在相应 Miri/KMiri 配置下生效。

## 先看结论

| 内核 | 内存/分配器形态 | KMiri 如何解释分配 | 生命周期粒度与主要边界 |
| --- | --- | --- | --- |
| Asterinas | 有页表；OSTD frame allocator 管理物理页，GlobalAlloc heap 在 slab slot 或 large slot 上分配 Rust 对象 | 页分配仍通过 page shim 记账；最近补充的 heap object shim 在全局堆 alloc/dealloc 边界报告对象 born/died，并返回带 Miri allocation 语义的指针 | 按 Rust `Layout` 建立/结束对象 allocation，slab 与 large allocation 都覆盖；不再应描述为旧的 `alloc_heap_slot` / `dealloc_heap_slot` 接口路径 |
| BlueOS | KMiri 板为无 MMU；allocator 管理一段 DRAM pool，使用 slab/buddy 等自身实现 | `[[pool]]` 把 allocator 管理的整段 DRAM 声明为 KMiri pool；分配器照常选地址，在 alloc/free/realloc 边界调用 `object_born`、`object_died`、`object_realloc_*` | pool 是后备大 allocation，活跃对象 allocation 覆盖其中对应区间；这样既能访问 allocator 管理元数据，也能检查对象边界和生命周期 |
| Tock | QEMU RV64 板的 kernel/app flash 与 app RAM 由 linker symbols 界定；当前对接没有 per-object allocator shim | `kmiri.toml` 用 `[[kalloc]]` 描述 app image、app memory 和设备寄存器后备区；KMiri 按固定地址提供这些区间 | 当前 checkout 是静态区域/地址布局级建模；没有证据表明 Tock heap 或 process allocator 已逐对象通知 KMiri，不能据此声称有对象级 heap UAF 检查 |

## Asterinas：页生命周期与 heap object 生命周期分开建模

Asterinas 这条路径有两个不同的对象层次，不能混为一谈：

1. **物理页层。** OSTD frame allocator 得到或释放物理页时，通过 `kern_miri_alloc_pages` / `kern_miri_dealloc_pages` 通知 KMiri。KMiri 跟踪物理页状态和初始化信息。页被改作特定用途（例如 slab、页表）时，OSTD 可用 `kern_miri_retype_pages` 声明用途及 slot 布局。
2. **Rust heap object 层。** OSTD 的 `GlobalAlloc::alloc` 从 heap allocator 拿到 slot 后，在交给调用方前调用 `kern_miri_object_born(ptr, layout.size(), layout.align())`。释放时在 block 放回 allocator 前调用 `kern_miri_object_died_layout`。因此对象的大小和对齐来自实际 `Layout`，并不把整个 slab 页或 allocator slot 容量误当成 Rust 对象大小。

这次 heap object tracking 是对原有页状态跟踪的重要补足。一个 slab 页可以一直存活，而页内某个 `Box` / `Vec` buffer 已经释放并被复用；只记页的 alloc/free 看不见这个较短的对象生命周期。现在每个堆分配能作为独立 Miri allocation 结束，旧指针后续访问可按 Miri 的 dangling/use-after-free、边界和借用规则诊断。large allocation 也经过同一 GlobalAlloc 边界，而不只依赖底层页跟踪。

```mermaid
sequenceDiagram
    participant Rust as Box/Vec 等调用方
    participant GA as OSTD GlobalAlloc
    participant Heap as slab 或 large-slot heap
    participant Shim as kern_miri_object_* shim
    participant KMiri as Miri allocation 与检查

    Rust->>GA: alloc(Layout)
    GA->>Heap: 分配实际 slot
    Heap-->>GA: allocator 原始地址
    GA->>Shim: object_born(ptr, size, align)
    Shim->>KMiri: 建立精确 Layout 的 allocation
    KMiri-->>GA: 返回对象指针
    GA-->>Rust: 带对象 provenance 的指针
    Rust->>KMiri: 对象读写，检查边界/初始化/借用/竞争

    Rust->>GA: dealloc(ptr, Layout)
    GA->>Shim: object_died_layout(ptr, size, align)
    Shim->>KMiri: 核对 Layout 并结束对象 allocation
    Shim-->>GA: 返回只用于 allocator 的地址指针
    GA->>Heap: 将 slot 放回空闲结构
```

### 为什么先结束对象，再交还 slot

OSTD 在调用底层 heap deallocate 前结束 KMiri object。这样 allocator 不会在旧对象仍活着时先把同一 slot 暴露给另一分配；若中断恰好在释放窗口分配同一位置，也不会让旧 allocation 与新对象生命周期重叠。对象结束后，allocator 仍需能访问 freelist 元数据，因此 KMiri 返回只携带地址、可供 allocator 操作的指针。

这条堆路径与页跟踪互补：

| 跟踪层 | 记录什么 | 能解决的问题 |
| --- | --- | --- |
| page shim / page state | 物理页是否分配、释放、retype，以及初始化状态 | 物理页状态错用、释放页访问、页后备内存一致性 |
| heap object shim | 每个 `Layout` 对应的对象 allocation 生命周期 | slab 页仍活跃时的对象 UAF、对象越界、错误释放布局及对象复用 |

### 当前可检查内容与限制

- `object_born` 为请求的 `size` 和 `align` 建立 Miri allocation；错误布局释放会诊断。
- `object_died_layout` 结束活跃对象，并为 allocator 返回仅带地址的指针，使底层 freelist/heap 可继续管理内存。
- 页面作为底层后备时仍由 page state 管理；对象跟踪不会取代页状态检查。
- 能否检出具体错误仍取决于测试是否执行到相关分配、释放和失效访问；Miri 报告还需按当前借用模型解释。
- 在当前 Asterinas 接入代码中，heap API 显示 born 与 layout-aware died；不应把 BlueOS 的 realloc begin/end 支持直接说成 Asterinas 同样有 allocator realloc hook。

## BlueOS：pool 后备区叠加对象生命周期通知

BlueOS 的 KMiri 板不使用 MMU，KMiri 配置中的 `page_table = false`。DRAM 中由内核 allocator 管理的区域在 `blueos/kmiri.toml` 中声明为 `[[pool]]`。分配器仍按自身 buddy/slab 策略运行，KMiri 不替它选地址；KMiri 在 pool 首次被访问时建立覆盖整段内存的 pool allocation，再由 allocator hooks 为实际分配/释放的 block 建立和结束更内层的 object allocation。

BlueOS 的 `allocator/notify.rs` 在 `#[cfg(miri)]` 下封装四个通知：

| allocator 时点 | 通知 | KMiri 效果 |
| --- | --- | --- |
| alloc/malloc/calloc 等成功返回前 | `kern_miri_object_born(ptr, size, align)` | 为刚发出的 block 建立精确大小/对齐的对象 allocation，并将返回指针交给调用方 |
| free/dealloc 前 | `kern_miri_object_died(ptr)` | 结束对象 allocation，再把可供 allocator 操作的地址指针传回 |
| realloc 调用 allocator 前 | `kern_miri_object_realloc_begin(ptr)` | 暂时从地址查找中移除旧对象，使 allocator 经 pool 后备内存操作 block |
| realloc 结束后 | `kern_miri_object_realloc_end(old, new, size, align)` | 成功时结束旧对象并创建新对象，保留可迁移范围的初始化/provenance；失败时保留旧对象 |

层级地址查找优先解析活跃的内层对象，之后才回落到 pool allocation。这个设计兼容“分配器代码按地址管理大块内存”与“Miri 对每个发给调用方的对象执行单独生命周期检查”两种需求。与 Asterinas 的页表+物理页映射方案不同，BlueOS 此处主要靠 pool+object 解释无 MMU 的 allocator 内存。

## Tock：静态 memory block 布局，不等于 heap object tracking

当前工作区固定的 Tock `qemu_rv64_virt` KMiri 板使用 `page_table = false`。板级 `kmiri.toml` 把 app image（`_sapps.._eapps`）、app RAM（`_sappmem.._eappmem`）及 UART、CLINT、VirtIO MMIO、PLIC 等后备区列为 `[[kalloc]]`。板级启动代码通过 linker symbols 取得 app image 和 app memory，再传给 `load_processes`。

这给 KMiri 提供了固定地址的解释器内存 backing，使 Tock kernel Rust 代码对这些区域的访问能落到有界的 allocation/设备模型中。但与 Asterinas、BlueOS 的 allocator hooks 有一个重要差别：在本地固定的 Tock checkout 中，未找到 `kern_miri_object_born/died/realloc_*` 一类 heap/process allocation 生命周期通知，也没有 `[[pool]]` 描述 allocator-managed process RAM。因此当前能够确认的是静态区域和地址布局建模；不能把整段 app memory backing 等同于每个 process heap object 的 allocation/free tracking，也不能宣称已覆盖 Tock 堆或 grant 分配生命周期的 UAF。

此外，当前固定 Tock 芯片代码在 `#[cfg(miri)]` 下短路 pending IRQ/sleep 路径，Tock 适配进度应按该 checkout 的实际实现和对应 PR 状态叙述；不要从 Asterinas/BlueOS 的 heap hooks 推断 Tock 已共享同等内存分配跟踪能力。若后续为 Tock allocator、grant region 或 process memory growth 增加对象 born/died 接口，应单独补充生命周期模型和回归测例。

## 跨内核对照与扩展方向

三种接入可概括为不同的边界：

| 关注点 | Asterinas | BlueOS | Tock 当前 checkout |
| --- | --- | --- | --- |
| 页表/物理页 | 有页表；按页跟踪并模拟地址翻译 | KMiri 板无 MMU；pool 是主要 allocator 后备内存 | 板配置关闭页表；按固定 kalloc 地址映射 |
| allocator 是否原样运行 | 是；OSTD allocator 继续选择 slot/large allocation | 是；内核 allocator 继续管理 pool | 测试板静态 app memory 布局为主；无 KMiri object hooks 证据 |
| 对象出生/死亡粒度 | GlobalAlloc 按 `Layout` 通知 | allocator hooks 按 `Layout` 通知 | 当前未发现逐对象通知 |
| realloc 生命周期 | 当前 Asterinas 对接代码未展示独立 realloc hook | `realloc_begin/end` 显式建模 | 当前未发现 KMiri realloc hook |
| 适合检查的错误 | 页状态错误、heap UAF、double free、越界及抽象机借用错误 | pool 内对象越界/UAF/生命周期错误、realloc 生命周期问题 | kernel 对固定内存区域的 Miri 可见访存问题；对象生命周期精度受静态 backing 限制 |

对新内核接入，建议先界定三个层次：**物理页或 pool 的 backing 生命周期**、**allocator 实际交付给 Rust 调用方的对象生命周期**、**对象在 realloc/复用/并发交错中的状态转移**。如果只配置固定内存区，KMiri 可把地址变成可访问的模拟内存，但不会自动知道内核何时将其中一段作为对象交付或释放。要检测这类 UAF，需要在真实 allocator 边界提供 born/died 通知，并确保通知返回给调用方的指针带有正确 Miri allocation 语义。

## 源码位置（永久链接）

[Asterinas OSTD GlobalAlloc 的 born/died 接入][asterinas-heap]、[Asterinas heap shim 声明][asterinas-shims]、[Asterinas 物理页 allocator 通知][asterinas-frames]、[KMiri kernel object 生命周期实现][kmiri-object]、[KMiri 页状态与地址映射][kmiri-physical-memory]。

[BlueOS allocator 通知封装][blueos-notify]、[BlueOS GlobalAlloc 与 realloc 调用点][blueos-allocator]、[BlueOS pool 配置][blueos-kmiri-config]。

[Tock QEMU RV64 KMiri 地址与 kalloc 配置][tock-kmiri-config]、[Tock 将 app image/app memory 传入进程加载器][tock-board-main]、[Tock KMiri 芯片中断路径适配][tock-chip]。

[asterinas-heap]: https://github.com/KMiri-rs/asterinas/blob/f1c77e7827f9c7fe256ce73dea0bed2a1d70a13b/ostd/src/mm/heap/mod.rs
[asterinas-shims]: https://github.com/KMiri-rs/asterinas/blob/f1c77e7827f9c7fe256ce73dea0bed2a1d70a13b/ostd/src/arch/miri/mod.rs
[asterinas-frames]: https://github.com/KMiri-rs/asterinas/blob/f1c77e7827f9c7fe256ce73dea0bed2a1d70a13b/ostd/src/mm/frame/allocator.rs
[kmiri-object]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/alloc_addresses/kernel_object.rs
[kmiri-physical-memory]: https://github.com/KMiri-rs/KMiri/blob/adf3e0f9ad90c0fa051d63790d0e2de65526bd24/src/mirch/physical_mem.rs
[blueos-notify]: https://github.com/KMiri-rs/vivoblueos-kernel/blob/1572306ef54c46293fc03b214daf73924082c4d4/kernel/kernel/src/allocator/notify.rs
[blueos-allocator]: https://github.com/KMiri-rs/vivoblueos-kernel/blob/1572306ef54c46293fc03b214daf73924082c4d4/kernel/kernel/src/allocator/mod.rs
[blueos-kmiri-config]: https://github.com/KMiri-rs/KMiri-rs/blob/a4373f95939b8f80cb8b73d80a98ffa28b79a3c2/blueos/kmiri.toml
[tock-kmiri-config]: https://github.com/KMiri-rs/tock/blob/74e3a62bcf48eee4d4f7bb95e4f493871e4ed629/boards/qemu_rv64_virt/kmiri.toml
[tock-board-main]: https://github.com/KMiri-rs/tock/blob/74e3a62bcf48eee4d4f7bb95e4f493871e4ed629/boards/qemu_rv64_virt/src/main.rs
[tock-chip]: https://github.com/KMiri-rs/tock/blob/74e3a62bcf48eee4d4f7bb95e4f493871e4ed629/chips/qemu_rv64_virt_chip/src/chip.rs
