# 内核内存分配建模

KMiri 要检查内核分配出的对象，首先要知道内存在哪、何时交给调用方、何时归还 allocator。本文分两部分说明：先介绍通用建模思路，再说明 Asterinas、DragonOS、BlueOS 和 Tock 各自采用的接入方式。每个原语的准确语义和报错条件见[内存记账](kernel-interface-semantics.md#r-ifs.memory)。

## KMiri 如何解释内核分配

r[kernel-allocation.general-model]

### 分配器照常工作，KMiri 跟踪分配边界

r[kernel-allocation.allocator-boundary]

KMiri 不替内核选择空闲地址，也不重写内核 allocator。内核仍运行自己的 frame allocator、slab、buddy 或其他分配器；适配层在关键边界告诉 KMiri：“这段内存现在成为一个对象”“这个对象现在归还给 allocator”。KMiri 据此为调用方创建或结束 Miri allocation，后续普通 Rust 读写仍由 Miri 检查。

一条典型的堆分配路径如下：

```mermaid
sequenceDiagram
    participant Caller as Box/Vec 等调用方
    participant Adapter as 内核 allocator 适配层
    participant Allocator as 内核 heap allocator
    participant KMiri as KMiri / Miri

    Caller->>Adapter: alloc(Layout)
    Adapter->>Allocator: 请求一块内存
    Allocator-->>Adapter: 返回地址
    Adapter->>KMiri: object_born(ptr, size, align)
    KMiri-->>Adapter: 返回带 Miri allocation 语义的对象指针
    Adapter-->>Caller: 返回对象指针
    Caller->>KMiri: 对象读写接受边界、初始化、借用和数据竞争检查

    Caller->>Adapter: dealloc(ptr, Layout)
    Adapter->>KMiri: object_died(ptr, size, align)
    KMiri-->>Adapter: 结束对象并返回 allocator 可用的地址指针
    Adapter->>Allocator: 归还这块内存
```

分配通知需要发生在内存交给调用方之前；释放通知需要发生在内存重新进入 allocator 的空闲结构之前。这样一个仍存活的大块后备内存中，即使某个小对象已被释放并复用，KMiri 仍能区分旧对象和新对象的生命周期。

### 两层生命周期：后备内存与分配对象

r[kernel-allocation.backing-and-object]

不同内核管理 allocator backing 的方式不同，但通常都要区分以下两层：

| 层次 | 含义 | KMiri 可检查的内容 |
| --- | --- | --- |
| 后备内存 | allocator 可管理的物理页、固定地址区域或 `pool` | 地址范围、页状态、初始化状态，以及 backing 是否仍可用 |
| 分配对象 | allocator 实际交付给 Rust 调用方的一次分配 | 对象大小/对齐、有效生命周期、对象内访问与释放后的访问 |

Asterinas 通过 page shim 跟踪物理页，再通过 heap object shim 跟踪堆对象。无 MMU 的 BlueOS 则把 allocator 管理的 DRAM 声明为 pool，再在 pool 内叠加对象 allocation。只有静态地址区域的配置可以提供 backing 和边界，但不会自动产生每次 heap alloc/free 的生命周期事件。

### 对象生命周期通知的作用

r[kernel-allocation.lifecycle-notifications]

- **分配时：** KMiri 按实际分配大小与对齐建立 Miri allocation，并把具有相应 provenance 的指针交给内核 allocator 适配层，再由它返回给 Rust 调用方。
- **释放时：** KMiri 结束对象 allocation。旧指针之后的访问可以被报告为 dangling/use-after-free；错误的释放布局也可在支持 layout-aware free 的路径上诊断。
- **复用时：** 同一地址再次分配代表新的对象生命周期。allocator 管理空闲链表等元数据时，需要使用 KMiri 返回的 allocator-side 地址指针，而不能通过已经结束的对象继续访问。
- **重新分配时：** 若适配层实现 realloc begin/end 通知，KMiri 可在 allocator 操作期间让旧对象退出地址查找，并在成功后建立新对象；失败时保留旧对象。

具体能否报告 UB 仍取决于测例是否执行到了相关分配、释放和失效访问，也取决于当前启用的 Miri 借用模型。固定地址 backing 本身不能替代对象生命周期通知。

## 四个内核的接入特点

r[kernel-allocation.kernel-adaptations]

### Asterinas：物理页和 GlobalAlloc 对象分别跟踪

r[kernel-allocation.asterinas]

Asterinas 的 OSTD 有页分配器和 Rust 全局堆分配器，因此 KMiri 在两个边界建模：

这些通知都从[钩子](kernel-interface.md#r-iface.porting.hooks)发出。

1. OSTD frame allocator 分配、释放物理页时，通过 `kern_miri_alloc_pages` / `kern_miri_dealloc_pages` 通知 KMiri。页帧起初为裸内存。交给 slab、页表等作为 Rust 分配时调用 `kern_miri_pool_born`，保留页帧原有的字节与初始化状态。块结束而页帧仍保留时，用 `kern_miri_pool_died` 交回裸页。
2. OSTD 的 `GlobalAlloc::alloc` 从 slab 或 large-slot heap 拿到地址后，在交给调用方前调用 `kern_miri_object_born(ptr, layout.size(), layout.align())`。释放时在内存交回 heap allocator 前调用 `kern_miri_object_died(ptr, layout.size(), layout.align())`，布局和分配时不同就报错。

第二层里，Miri allocation 的大小和对齐按 Rust 实际 `Layout` 建立，而不是按整个 slab 页或 slot 容量建立。因此，页仍被 allocator 使用时，页内一个已释放对象仍能结束自己的 Miri allocation。slab 与 large allocation 都经过 `GlobalAlloc` 的对象通知路径。

释放顺序也有意义：Asterinas 先结束对象，再将 slot 归还 allocator。这样旧对象不会在 allocator 已开始复用该地址时仍被 KMiri 当作活对象；allocator 后续操作通过仅携带地址的指针访问空闲结构。

**适合检查：** 物理页状态问题、heap use-after-free、错误释放布局、对象越界，以及 Miri 借用模型能识别的内存错误。具体覆盖仍取决于测试执行路径。

### DragonOS 的页块和虚拟连续对象

r[kernel-allocation.dragonos]

DragonOS 将分配出来的页帧立即作为 Rust 内存使用。页分配器调钩子 `frames_allocated`，移植层先按物理地址和页数通知 `alloc_pages`，再用线性映射中的指针和字节数通知 `pool_born`；归还时 `frames_freed` 按相反的次序通知。slab 在块内交付小对象，由全局分配器按布局通知 `object_born` 和 `object_died`。`vmalloc` 的虚拟连续区域可以跨越不连续的物理页帧，同样用 `pool_born` 和 `pool_died` 声明，KMiri 按页表找到各页帧。

### BlueOS：无 MMU 的 DRAM pool 加对象通知

r[kernel-allocation.blueos]

BlueOS 的 KMiri 板设置 `page_table = false`，allocator 管理的 DRAM 区间在 `kmiri.toml` 中声明为 `[[pool]]`。BlueOS 的 buddy/slab allocator 继续按自己的规则分配地址，KMiri 不替 allocator 做地址选择。

BlueOS allocator 在分配器边界调用 `allocator/memory_hooks.rs` 里的[钩子](kernel-interface.md#r-iface.porting.hooks)。在 KMiri 板上，移植层把它们换成下面的原语：

| allocator 操作 | 移植层调的原语 |
| --- | --- |
| 分配成功 | `object_born(ptr, size, align)` |
| 释放前 | `object_died(ptr, size, align)`；C 接口的 `free`、`free_align` 不知道原来的大小，两个都填「不知道」 |
| realloc 前后 | `object_realloc_begin(ptr)`、`object_realloc_end(old, new, size, align)` |

KMiri 把 pool 作为覆盖 allocator 可管理区域的后备 allocation，再优先把地址解析到其中活跃的对象 allocation。allocator 因而可以在 pool 上维护自己的元数据，KMiri 同时能检查发给调用方的对象边界和生命周期。realloc 成功时，KMiri 建立新的对象并保留可迁移范围内的初始化状态；失败时保留旧对象。realloc 期间旧块被别的 CPU 分走时怎样判，见[扩缩](kernel-interface-semantics.md#r-ifs.memory.realloc)。

**与 Asterinas 的区别：** BlueOS 这条路径用 pool 描述无 MMU 的 allocator backing，不走 Asterinas 的页表翻译和物理页对象映射；同时 BlueOS 当前接入还显式封装了 realloc 生命周期通知。

### Tock 的应用内存与 grant

r[kernel-allocation.tock]

Tock 有两块 KMiri 板，内存的写法相同：`page_table = false`，`[[kalloc]]` 为应用镜像区和设备寄存器窗口提供固定地址的分配（驱动持有指向寄存器窗口的引用，所以那里要有分配；对寄存器的读写仍然交给设备）。`_sappmem.._eappmem` 则是 `[[pool]]` 声明的 `AppMem`。加载应用后，内核从中划出进程内存。

`ProcessStandard` 从进程内存顶端划出 grant 指针表、upcall 队列、进程结构和各个 grant。它通过钩子 `object_allocated` 取得各对象的指针，回收 grant 时用 `object_freed` 结束对应分配。不装应用时走不到这些路径。

## 总结

r[kernel-allocation.summary]

KMiri 的通用思路是把 allocator 看作黑盒保留原样，在分配边界将内核对象生命周期同步给 Miri。四种内核的差异主要在于 allocator backing 和 hook 的粒度：

| 内核 | backing 建模 | 对象分配生命周期 | realloc |
| --- | --- | --- | --- |
| Asterinas | 物理页状态 + 页表地址翻译 | GlobalAlloc 按实际 `Layout` 通知 | 无专用 realloc 通知 |
| DragonOS | 页帧分配后立即建块 | slab 对象按布局通知，vmalloc 另记虚拟连续对象 | 无专用 realloc 通知 |
| BlueOS | 无 MMU DRAM `[[pool]]` | allocator hooks 按实际 block 通知 | 有 begin/end 通知 |
| Tock | 应用内存 `[[pool]]` 与固定 `[[kalloc]]` 区域 | 进程结构、队列和 grant 等按对象通知 | 无专用 realloc 通知 |

因此，固定内存区解决的是“地址落在哪里、可访问范围多大”；对象 born/died 通知解决的是“某次分配什么时候开始、什么时候结束”。后者是让 KMiri 检测 allocator 复用后 UAF 等错误的关键。

## 源代码

r[kernel-allocation.sources]

- 解释器的[对象生命周期][object]和[物理页状态][phys]。
- 星绽的[页帧分配][frames]、[slab][slab]和[全局堆][heap]。
- DragonOS 的[钩子的实现][notify]、[页分配器][buddy]、[全局分配器][dos-heap]和[虚拟连续分配][vmap]。
- BlueOS 的[池配置][pool]和[分配器的钩子][blueos]。
- Tock 的[板级配置][board]、[进程内存分配][process]和[钩子][tock]。

[object]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/alloc_addresses/kernel_object.rs
[phys]: https://github.com/KMiri-rs/KMiri/blob/313f646461c6d992e05143a452096a3745f275af/src/mirch/physical_mem.rs
[frames]: https://github.com/KMiri-rs/asterinas/blob/9b048c7aae5b2ebf70d1951f9a23945eb2beae07/ostd/src/mm/frame/allocator.rs
[slab]: https://github.com/KMiri-rs/asterinas/blob/9b048c7aae5b2ebf70d1951f9a23945eb2beae07/ostd/src/mm/heap/slab.rs
[heap]: https://github.com/KMiri-rs/asterinas/blob/9b048c7aae5b2ebf70d1951f9a23945eb2beae07/ostd/src/mm/heap/mod.rs
[notify]: https://github.com/KMiri-rs/DragonOS/blob/a114dafd8ca2e0523d9cd966d8e97c3244c92e2f/kernel/src/arch/kmiri/memory_hooks.rs
[vmap]: https://github.com/KMiri-rs/DragonOS/blob/a114dafd8ca2e0523d9cd966d8e97c3244c92e2f/kernel/src/mm/vmalloc.rs
[pool]: https://github.com/TongmingLAIC/KMiri-rs/blob/1456ca127a4c0ed3be3ef86b8c0a5d7d0d9252d5/blueos/kmiri.toml
[blueos]: https://github.com/KMiri-rs/vivoblueos-kernel/blob/4fd60743fbd14f79e841c52117c9b0b4b6ee9def/kernel/kernel/src/allocator/memory_hooks.rs
[board]: https://github.com/KMiri-rs/tock/blob/0b8e25cb7e339c1603ef49d1a7488dbe0a0ab986/boards/configurations/kmiri/kmiri-test-ci/kmiri.toml
[process]: https://github.com/KMiri-rs/tock/blob/0b8e25cb7e339c1603ef49d1a7488dbe0a0ab986/kernel/src/process_standard.rs
[tock]: https://github.com/KMiri-rs/tock/blob/0b8e25cb7e339c1603ef49d1a7488dbe0a0ab986/kernel/src/memory_hooks.rs
[buddy]: https://github.com/KMiri-rs/DragonOS/blob/a114dafd8ca2e0523d9cd966d8e97c3244c92e2f/kernel/src/mm/allocator/buddy.rs
[dos-heap]: https://github.com/KMiri-rs/DragonOS/blob/a114dafd8ca2e0523d9cd966d8e97c3244c92e2f/kernel/src/mm/allocator/kernel_allocator.rs
