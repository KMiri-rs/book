# 通明湖中心开源 KMiri，结合大模型审计与解释执行检测 Rust 内核中的未定义行为

近日，北京通明湖信息技术应用创新中心（简称：“通明湖中心”）开源了 KMiri，它是一款面向内核开发者和安全研究人员的动态检测工具，能在运行 Rust 内核原有测试时发现未定义行为，也能验证人工智能（AI）大模型审计代码时提出的疑点。

## 内核测试与大模型审计的共同难题
r[announcement.problem]

内核释放内存后，旧指针仍可能读到原来的值。在 Rust 中，这次读取已构成**未定义行为**，语言不再保证程序会怎样运行。一旦内存重新分配，旧指针就可能读到其他进程的私有数据。

- **测试可能漏检。** 在全系统模拟器 QEMU 上，只核对返回值就会漏掉这次违规访问。即便稍后崩溃，也得结合日志倒查原因。
- **审计可能误报。** 大模型能快速找到释放和读取两处代码，却可能漏看一把锁。维护者要核实释放者是否必须等读取结束。

如图 1 所示，KMiri 逐次检查内存访问。大模型可以把疑点写成测试，再根据诊断调整输入、修正判断。

![原有测试与大模型构造的用例进入同一解释执行环境，诊断结果用于调整测试](./kmiri-port-design.svg)

图 1　KMiri 系统架构与大模型辅助验证流程

## KMiri 如何扩展 Miri 的抽象机器
r[announcement.abstract.machine]

Rust 官方维护的动态检测工具 Miri 实现了一台**抽象机器**。它逐步执行编译器生成的中级中间表示（MIR），记录每一步怎样改变程序状态，依据 Rust 语义规则检查操作是否合法。详见 POPL 2026 论文[《Miri: Practical Undefined Behavior Detection for Rust》][miri]。

普通应用依赖操作系统管理内存、调度任务。内核自己承担这些职责，还要执行 Miri 无法处理的汇编指令。多数 Rust 内核按处理器架构划分模块。开发者可以并列增加一个**伪架构模块**，用解释器提供的基本操作（原语）代替汇编指令，保留原有的调度器、分配器和驱动。

图 2 中的四个模型在 MIR 层共同回答一个问题。一次内存访问是否合法，取决于访问时机、对象是否有效、跨核读写是否同步，以及设备是否有权访问。

![内核抽象机器的四个模型及其与解释器和动态检查的关系](./kmiri-abstract-machine.svg)

图 2　KMiri 内核抽象机器。白色表示沿用 Miri 的组件，蓝色表示修改，黄色表示新增。

### 执行模型与中断时机
r[announcement.execution]

内核决定每个核心运行哪个任务，KMiri 控制各核心交替执行的顺序。借助虚拟时钟，KMiri 能在中断开启时，让定时器在指定的两步操作之间到期。

图 3 的[对照用例][irq-control]只在每段连续指令的开头触发中断。取指针和读数据在同一段内，20 次读取都错过了关键时机。改在两步之间触发中断，处理函数释放了旧对象，恢复执行时 KMiri 就能[定位违规读取][irq-report]。

![中断发生在取指针之前时读到新对象，发生在取指针之后时旧指针已失效](./kmiri-execution.svg)

图 3　同一段读取代码，中断时机改变了结果

逐步解释执行耗时较长。团队正在开发快照机制，保存启动后的内核和解释器状态，避免每次调整中断时机都要重跑启动过程。

### 内存模型与对象生命周期
r[announcement.memory]

同一页内存里，有些对象仍在使用，有些已被释放。KMiri 通过页表定位物理内存，靠分配器通知跟踪对象的分配与释放。BlueOS 的测试配置不用页表，也能跟踪对象。

在图 4 的[复用测试][reuse]中，新旧对象地址相同。Miri 仍能根据指针来源识别出对旧对象的访问。

![同一内存位置先后分给两个对象，重新分配后只有新指针对应当前对象](./kmiri-memory.svg)

图 4　同一地址上的两次分配

### 并发模型与跨核同步
r[announcement.concurrency]

日志里的读写有先后，程序却未必保证这个顺序。KMiri 把核间中断纳入 Miri 的同步记录，追踪一个核心发出的通知何时被另一个核心接收。

图 5 中，甲核[先写入再通知][ipi-before]，乙核处理中断时可以读到该值。若甲核[先通知再写入][ipi-after]，乙核也写同一位置，两次普通写入缺少同步，KMiri 会报告数据竞争。

![通知前的写入先于中断处理，通知后的写入与处理函数中的写入缺少同步](./kmiri-concurrency.svg)

图 5　通知前后写入的区别

### 设备模型与内存授权
r[announcement.devices]

设备能直接读写内存。KMiri 拦截驱动对设备寄存器的操作，模拟设备响应，把设备读写也交给 Miri 检查。

KMiri 还检查授权的范围、方向和有效期。图 6 的[用例][dma]中，驱动收回写权限后，设备再次写入仍然有效的缓冲区。KMiri 将这类越权访问与 Rust 未定义行为分开报告。

![同一缓冲区在授权期间允许设备写入，授权撤销后拒绝相同的写入](./kmiri-devices.svg)

图 6　缓冲区仍在，设备写权限已撤销

## 用系统调用表达用户态测试
r[announcement.results]

星绽用 C 测试进程间的内存共享，Tock 用 C 测试指示灯，DragonOS 用 C++ 测试文件同步，X-Kernel 用 Rust 测试进程数量限制。大模型能批量转写这些测试，用 Rust 库 `kmiri_user` 统一描述应用向内核发起的系统调用、参数和预期结果。

图 7 中的 [C++ 原测试][sync-cpp]和 [Rust 版][sync-rust]都在同步后核对文件读写位置。

![两版测试依次设置位置、同步文件数据、检查读写位置是否保持不变](./kmiri-test-comparison.svg)

图 7　文件同步测试转写前后的代码对照

团队核对了[星绽的 6 项和 DragonOS 的 41 项测试][comparison]，转写前后的系统调用和返回结果均一致。大模型无法保证每次转写都等价，但新序列若通过合法调用触发未定义行为，同样是有效反例。

## 从复现问题到验证补丁
r[announcement.application]

图 3 中，第一组测试通过，第二组却复现了错误。要排除大模型提出的疑点，还需核实锁或中断屏蔽能否阻止第二组中的执行顺序。

问题复现后，维护者可以用触发组和对照组复查补丁，确认违规访问消失且功能正常。

我们已向上游仓库提交问题报告，或按项目安全政策通过邮件披露。本文暂不公开漏洞细节及其对应的内核。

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
