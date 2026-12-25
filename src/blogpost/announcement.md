# 通明湖中心开源 KMiri，让 AI 审计 Rust 内核有了可复现的证据

近日，北京通明湖信息技术应用创新中心（简称：“通明湖中心”）开源了 KMiri，它是一款面向内核开发者和安全研究人员的动态检测工具，用于识别 Rust 内核中的未定义行为、验证人工智能（AI）大模型的审计结果。

## 中断如此频繁，为什么测试一次都没出错？
r[announcement.problem]

程序先从共享变量里复制指针，再用它读数据。定时器中断时，处理函数让共享变量指向新对象，释放旧对象。

图 1 对比了 KMiri 的两组测试。区别只在于，处理中断时，程序是否已经复制了指针。

![第一组中断超过 20 次，20 次读取均通过。第二组在复制指针后中断，恢复时局部副本仍指向已释放的旧对象，KMiri 报告违规读取。](./kmiri-execution.svg)

图 1　[第一组][irq-control]读到新对象，[第二组][irq-report]用旧指针读取已释放的对象

哪怕读回了原值，这次读取也已构成 Rust 中的**未定义行为**，程序的行为不再有保障。如果内存转手分给了另一个进程，旧指针甚至可能读到对方的私有数据。

大模型审计内核，很快就能找到一处读取和一处释放。维护者还得弄清楚，中断真能插进这两步之间吗？即便在全系统模拟器 QEMU 上跑出了崩溃，往往还得翻日志倒查原因。

如图 2 所示，大模型把猜想写成测试，交给 KMiri 运行，再根据诊断调整测试。即使事先没人怀疑这段代码，KMiri 跑内核原有测试时也会逐次检查内存访问。

![原有测试与大模型构造的用例进入同一解释执行环境，诊断结果用于调整测试](./kmiri-port-design.svg)

图 2　KMiri 如何配合大模型验证审计结果

## KMiri 如何扩展 Miri 的抽象机器
r[announcement.abstract.machine]

Rust 官方维护的 Miri 已经能在运行用户程序时发现这类错误。它实现了一台**抽象机器**，逐步执行编译器生成的中级中间表示（MIR），按 Rust 的规则检查每一步操作。详见 POPL 2026 论文[《Miri: Practical Undefined Behavior Detection for Rust》][miri]。

那把内核交给 Miri 跑，难在哪儿？

应用靠操作系统分配内存、调度任务。内核自己承担这些工作，还得执行 Miri 无法处理的汇编指令。

许多 Rust 内核按架构划分模块。团队在 x86-64、RISC-V 等模块旁增加一个**伪架构模块**，用解释器提供的原语代替硬件指令，保留原有的调度器、分配器和驱动。

如图 3 所示，KMiri 在 MIR 层补上四个模型，让 Miri 原有的检查也能用在内核里。

![内核抽象机器的四个模型及其与解释器和动态检查的关系](./kmiri-abstract-machine.svg)

图 3　白色部分沿用 Miri，蓝色部分经过修改，黄色部分为 KMiri 新增

### 执行模型让中断落在两步操作之间
r[announcement.execution]

回看图 1，为什么第一组中断这么多，却次次错过？它只在每段连续指令的开头触发中断，而复制指针和读取就在同一段里。

KMiri 把[中断时机][irq-design]也当作测试输入。借助虚拟时钟，它能让定时器在两步之间到期。内核允许中断时，KMiri 把控制权交给内核的中断处理函数，返回后由 Miri 检查接下来的读取。

解释执行耗时较长。团队正在开发快照机制，保存启动后的内核和解释器状态，避免每次调整中断时机都得重启内核。

### 内存模型分得清同一地址上的两个对象
r[announcement.memory]

如果新对象恰好占了旧对象的地址呢？

页表能定位物理内存，却分不清同一页上哪些对象已释放。KMiri 让内核分配器把每次分配和释放都告诉解释器。图 4 的[复用测试][reuse]中，Miri 根据指针来源就能识别出对旧对象的访问。

![同一内存位置先后分给两个对象，重新分配后只有新指针对应当前对象](./kmiri-memory.svg)

图 4　地址相同，旧指针却不能用来访问新对象

### 并发模型检查跨核读写的先后关系
r[announcement.concurrency]

日志里甲核先写、乙核后读，下次运行还能保证这个顺序吗？

KMiri 把核间中断的发送和接收纳入 Miri 的同步记录。图 5 中，甲核[先写入再通知][ipi-before]，乙核收到通知后就能读到该值。若甲核[发完通知才写][ipi-after]，乙核也在处理中断时写同一位置，通知就约束不了这两次写入的顺序。KMiri 会报告数据竞争。

![通知前的写入先于中断处理，通知后的写入与处理函数中的写入缺少同步](./kmiri-concurrency.svg)

图 5　跨核通知能保证哪些操作的先后顺序

### 设备模型检查谁还有权访问内存
r[announcement.devices]

内存还在，设备就能一直往里写吗？

KMiri 拦截驱动对设备寄存器的操作，模拟设备响应。Miri 检查设备读写，KMiri 还检查授权范围、方向和有效期。

图 6 的[测试][dma]中，驱动收回写权限后，设备再次写入仍然有效的缓冲区。KMiri 将这类设备越权与 Rust 未定义行为分开报告。

![同一缓冲区在授权期间允许设备写入，授权撤销后拒绝相同的写入](./kmiri-devices.svg)

图 6　同一块缓冲区，第二次写入时授权已撤销

## 把不同内核的用户态测试交给大模型转写
r[announcement.results]


星绽用 C 测试进程间的内存共享，DragonOS 用 C++ 测试文件同步，X-Kernel 用 Rust 测试进程数量限制。语言不同，应用向内核发出的请求却都能用系统调用来表达。

图 7 中，大模型用 Rust 库 `kmiri_user` [改写][sync-rust]了 [C++ 原测试][sync-cpp]，去掉框架代码，只保留设置文件位置、同步数据、核对位置三个动作。

![两版测试依次设置位置、同步文件数据、检查读写位置是否保持不变](./kmiri-test-comparison.svg)

图 7　文件同步测试转写前后的代码对照

团队核对了[星绽的 6 项和 DragonOS 的 41 项测试][comparison]，转写前后的系统调用和返回结果均一致。大模型批量转写成本低，即使调用序列有差异，只要合法调用触发了未定义行为，就多了一条新测试。

## 留给维护者一条能重跑的测试
r[announcement.application]

开头的第一组测试通过了，疑点却还在。有了第二组，维护者就能在同一时机触发中断，检查补丁能否消除违规访问，再跑第一组确认原有功能正常。

团队已向相关内核的上游仓库提交问题报告，或按项目安全政策通过邮件披露。本文暂不公开漏洞细节及其对应的内核。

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
