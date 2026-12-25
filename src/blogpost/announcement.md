# 通明湖中心开源 KMiri，让 AI 审计 Rust 内核有了可复现的证据

近日，北京通明湖信息技术应用创新中心（简称：“通明湖中心”）开源了 KMiri，它是一款面向内核开发者和安全研究人员的动态检测工具，用于识别 Rust 内核中的未定义行为、验证人工智能（AI）大模型的审计结果。

假设你收到一份 AI 审计报告，指出内核可能在释放内存后继续读取它。两处代码都标得清清楚楚，可你跑了一遍测试，一切正常。

**程序读到这里时，那块内存到底有没有被释放？**

大模型很快就能列出不少疑点。维护者却得逐条查调用路径、核对锁的保护范围，还得请报告者补充复现步骤。

如图 1 所示，大模型把推测写成测试，KMiri 逐步执行内核代码，直接指出违规操作。内核原有测试也能获得同样的检查。

![原有测试与大模型构造的用例进入同一解释执行环境，诊断结果用于调整测试](./kmiri-port-design.svg)

图 1　从内核原有测试和 AI 审计线索到运行时诊断

KMiri 已接入星绽、Tock、BlueOS、X-Kernel 和 DragonOS。团队还用大模型转写了 47 项用户态测试。

## 为什么读到了正确的值，程序却已经出错？
r[announcement.problem]

释放内存未必会清空数据。旧指针即使读回原值，也已触发**未定义行为**，Rust 不再保证程序如何运行。若内存分给了另一个进程，读到的可能是对方的私有数据。

在全系统模拟器 QEMU 上，只看返回值就会漏检。即使稍后崩溃，也得翻日志倒查原因。有时测试压根没碰上出错的时机。

图 2 是 KMiri 的一组对照实验。程序先复制指针，再读数据。定时器中断时，处理函数会换上新对象、释放旧对象。

![第一组中断超过 20 次，20 次读取均通过。第二组在复制指针后中断，恢复时局部副本仍指向已释放的旧对象，KMiri 报告违规读取。](./kmiri-execution.svg)

图 2　[第一组][irq-control]读取 20 次都正常，[第二组][irq-report]在复制指针后中断，旧指针随即失效

## Rust 已经有了 Miri，为什么还需要 KMiri？
r[announcement.miri]

Rust 官方维护的 Miri 已能检测用户程序中的这类错误。它实现了一台**抽象机器**，逐步执行编译器生成的中级中间表示（MIR），按 Rust 规则检查每一步。详见 POPL 2026 论文[《Miri: Practical Undefined Behavior Detection for Rust》][miri]。

应用靠操作系统分配内存、调度任务。内核自己做这些事，还要执行 Miri 无法处理的汇编指令。

好在指针读取仍遵循 Rust 规则。要复用 Miri 的检查，关键是让它知道硬件和内核做了什么。

许多 Rust 内核按架构分模块。团队在 RISC-V 等模块旁增加**伪架构模块**，用解释器原语代替硬件指令，保留原有调度器、分配器和驱动。

## KMiri 如何扩展 Miri 的抽象机器
r[announcement.abstract.machine]

图 3 中的四个模型在 MIR 层描述内核与硬件的交互。

![内核抽象机器的四个模型及其与解释器和动态检查的关系](./kmiri-abstract-machine.svg)

图 3　白色沿用 Miri，蓝色为修改，黄色为新增

### 执行模型让中断落在两步操作之间
r[announcement.execution]

图 2 第一组只在连续指令段开头触发中断。复制指针和读取在同一段里，中断再频繁也插不进去。

KMiri 把[中断时机][irq-design]当作测试输入。内核允许中断时，虚拟时钟能让定时器在两步之间到期，处理函数返回后，Miri 随即检查读取。

解释执行较慢。团队正开发快照机制，保存启动后的状态，免去反复启动内核的开销。

### 内存模型分得清同一地址上的两个对象
r[announcement.memory]

页表能定位物理内存，分配器才知道哪些对象已释放。KMiri 让分配器通知解释器。图 4 的[测试][reuse]中，即使地址复用，Miri 仍能根据指针来源识别对旧对象的访问。

![同一内存位置先后分给两个对象，重新分配后只有新指针对应当前对象](./kmiri-memory.svg)

图 4　地址相同，旧指针却不能用来访问新对象

### 并发模型检查跨核读写的先后关系
r[announcement.concurrency]

日志中的先后顺序未必有同步保证。KMiri 让 Miri 跟踪核间通知。图 5 中，甲核[先写再通知][ipi-before]，乙核收到通知后能读到该值。若甲核[通知后才写][ipi-after]，乙核也写同一位置，两次写入缺少同步，KMiri 会报告数据竞争。

![通知前的写入先于中断处理，通知后的写入与处理函数中的写入缺少同步](./kmiri-concurrency.svg)

图 5　跨核通知能保证哪些操作的先后顺序

### 设备模型检查谁还有权访问内存
r[announcement.devices]

KMiri 拦截驱动对设备寄存器的操作，模拟设备响应。Miri 检查设备读写，KMiri 还检查授权范围、方向和有效期。

图 6 的[测试][dma]中，缓冲区仍有效，设备写权限却已撤销。KMiri 把再次写入报告为设备越权，区别于 Rust 未定义行为。

![同一缓冲区在授权期间允许设备写入，授权撤销后拒绝相同的写入](./kmiri-devices.svg)

图 6　同一块缓冲区，第二次写入时授权已撤销

## 大模型如何转写用户态测试？
r[announcement.results]

星绽用 C 测试内存共享，DragonOS 用 C++ 测试文件同步，X-Kernel 用 Rust 测试进程数量限制。语言各异，内核收到的却都是系统调用。

图 7 中，大模型用 Rust 库 `kmiri_user` [改写][sync-rust]了 [C++ 原测试][sync-cpp]，去掉框架代码，只保留设置文件位置、同步数据、核对位置三个动作。

![两版测试依次设置位置、同步文件数据、检查读写位置是否保持不变](./kmiri-test-comparison.svg)

图 7　文件同步测试转写前后的代码对照

## 转写后的测试还等价吗？
r[announcement.comparison]

[星绽的 6 项和 DragonOS 的 41 项测试][comparison]，转写前后的调用顺序和返回结果都一致。探索新路径时，大模型还能根据诊断调整参数和顺序。只要合法调用触发了未定义行为，就多了一条新用例。

团队已向相关内核的上游仓库提交问题报告，或按项目安全政策通过邮件披露。本文暂不公开漏洞细节及其对应的内核。

## 写在最后
r[announcement.application]

开头那份报告若附上图 2 的两组测试，维护者就能看到哪一步出了错，修复后还能在同一时机触发中断，复查补丁。

大模型降低了提出安全疑点的成本。KMiri 要降低的，是维护者逐一验证这些疑点的成本。

## 相关成果
r[announcement.links]

代码仓库：【[通明湖中心 KMiri 项目](https://github.com/TongmingLAIC/KMiri-rs)】

[miri]: https://doi.org/10.1145/3776690
[sync-cpp]: https://github.com/KMiri-rs/DragonOS/blob/ebc7848074bb9fc16f7d73786361fc00c97be5e8/user/apps/tests/dunitest/suites/normal/fdatasync.cc#L87-L97
[sync-rust]: https://github.com/TongmingLAIC/KMiri-rs/blob/06b8b2f0647f635fa5105b1406594a05e06dfb01/user-programs/dragonos/fdatasync.rs#L115-L129
[comparison]: https://github.com/TongmingLAIC/KMiri-rs/pull/488
[irq-control]: https://github.com/KMiri-rs/KMiri/blob/ab743c1f503394bb6fb6aa5d420d9965078e918f/tests/pass/kmiri/irq-every-block-misses-in-block-window.rs
[irq-report]: https://github.com/KMiri-rs/KMiri/blob/ab743c1f503394bb6fb6aa5d420d9965078e918f/tests/fail/kmiri/irq-point-in-block-uaf.stderr
[reuse]: https://github.com/TongmingLAIC/KMiri-rs/blob/06b8b2f0647f635fa5105b1406594a05e06dfb01/tests/heap-vec-raw-uaf-reused/src/lib.rs
[ipi-before]: https://github.com/KMiri-rs/KMiri/blob/ab743c1f503394bb6fb6aa5d420d9965078e918f/tests/pass/kmiri/smp-ipi-happens-before.rs
[ipi-after]: https://github.com/KMiri-rs/KMiri/blob/ab743c1f503394bb6fb6aa5d420d9965078e918f/tests/fail/kmiri/smp-ipi-race-after-send.rs
[dma]: https://github.com/KMiri-rs/KMiri/blob/ab743c1f503394bb6fb6aa5d420d9965078e918f/tests/fail/kmiri/dma-map-after-unmap.rs
[irq-design]: https://github.com/TongmingLAIC/KMiri-rs/discussions/322
