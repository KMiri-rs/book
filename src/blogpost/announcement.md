# AI 报出的内核隐患，真的能触发吗？通明湖中心开源 KMiri

近日，北京通明湖信息技术应用创新中心（简称：“通明湖中心”）开源了 KMiri，它是一款面向操作系统内核开发者和安全研究人员的动态检测工具，帮助他们验证人工智能（AI）大模型在审计 Rust 内核代码时提出的安全疑点。

## 测试通过了，内核就没有出错吗？
r[announcement.problem]

内核释放一块内存后，又通过旧指针读了一次。只要内容还没被覆盖，读出的值就可能符合预期，测试也会通过。

在 Rust 语言中，这属于**未定义行为**。从这一步起，语言不再保证程序会怎样运行。内核掌管整个系统的内存，同一地址下次存放的可能是另一个进程的私有数据。

**错误发生了，却很难看见。** 在全系统模拟器 QEMU 上，即使观察到崩溃，开发者往往也要结合日志倒推，才能找到最初出错的那次访问。

**大模型提出疑点，核实却很费时。** 大模型能以较低成本并行审阅大量代码。维护者却要跨模块核对执行顺序。模型漏看一把锁，就可能让双方反复讨论一条走不通的路径。

## 让检查器在出错的那一步给出证据
r[announcement.design]

Rust 官方维护的动态检测工具 Miri 逐步执行编译器生成的中级中间表示（MIR），按语言和编译器专家总结的规则检查每一步。即使读出的值正确，它也能指出违规访问。详见程序设计语言原理会议（POPL 2026）论文[《Miri: Practical Undefined Behavior Detection for Rust》][miri]。

如图 1 所示，KMiri 运行内核原有测试和大模型构造的用例，把诊断结果反馈给开发者和大模型。

![内核原有测试和大模型构造的测试都能进入解释器，内核通过伪架构调用模拟机器，检查器把诊断反馈给开发者和大模型](./kmiri-port-design.svg)

图 1　KMiri 系统架构与大模型辅助验证流程

## KMiri 如何扩展 Miri 的抽象机器
r[announcement.abstract.machine]

**抽象机器**规定程序运行时要记录哪些状态，每一步操作怎样改变这些状态。比如，释放内存时，Miri 会记下哪个对象已经失效。

普通应用依赖操作系统管理内存、切换任务。内核却要自己完成这些工作，还会用汇编指令切换页表。Miri 无法直接执行这些指令。KMiri 在 MIR 层扩展抽象机器，定义这些操作如何改变机器状态。

许多 Rust 内核把不同处理器的专用代码放在并列模块里。开发者可以在旁边增加一个**伪架构模块**，用解释器提供的基本操作（原语）代替汇编指令，保留内核自己的调度器、内存分配器和驱动。

图 2 展示了内核抽象机器中四个模型的分工。

- **执行模型**控制各个处理器核心交替执行的顺序和中断到来的时机。
- **内存模型**按页表把虚拟地址翻译成物理地址，跟踪内存的分配与回收。
- **并发模型**检查多个核心或设备访问同一块内存时是否正确同步。
- **设备模型**模拟外设响应内核请求的过程，记录外设获准读写的内存范围。

![KMiri 内核抽象机器的执行、内存、并发和设备模型，以及它们与解释器和动态检查的关系](./kmiri-abstract-machine.svg)

图 2　KMiri 内核抽象机器。白色表示沿用 Miri 的组件，蓝色表示修改，黄色表示新增。

有了内核的分配和回收记录，即使地址已被复用，Miri 也能识别出开头的旧指针来自已释放的对象。

## 为什么把用户态测试转写成系统调用序列？
r[announcement.results]

应用通过系统调用请求内核读写文件、创建进程。验证内核时，关键是应用按什么顺序发出请求、传了哪些参数、怎样使用返回值。

- **降低编写成本。** 大模型能以较低成本快速生成测试，也能批量转写已有用例，省去与内核交互无关的逻辑。
- **统一表达。** 星绽的[内存映射测试][aster-test]用 C 编写，BlueOS 的库测试既有 [C][blue-c] 也有 [C++][blue-cpp]。KMiri 统一用 Rust 库 `kmiri_user` 表达调用序列。Tock 的[指示灯示例][tock-blink]就从 C 转写成了 Rust。
- **让差异产生新用例。** 图 3 中，[C++ 原测试][sync-cpp]和 [Rust 改写版][sync-rust]都检查同步后读写位置是否不变。若改成连续同步两次再检查，就多了一项测试。

![两版代码都把文件读写位置设为 3，同步数据，再确认位置仍为 3。精简版直接检查三次系统调用的返回值。](./kmiri-test-comparison.svg)

图 3　文件同步前后的读写位置检查

团队逐项核对了[两套内核的 47 项测试][comparison]，转写前后的系统调用和返回结果均一致。

## 怎样区分误报和暂时没能复现的问题？
r[announcement.feedback]

KMiri 报错后，大模型可以去掉推测的触发条件，重跑一次作对照。若没有报错，先看测试是否走到可疑位置，再核对模型是否漏看了保护措施。

2026 年 11 月 28 日，团队将 90 条 AI 报告按根因合并为 55 项。其中 9 项判为误报，KMiri 均执行到可疑位置且未报错，开发者也能从代码中解释操作为何合法。另有 32 项超出当时的检查范围或缺少相应模型，无法判定。**一次没有复现，不足以认定是误报。**

## 从安全审计到补丁复查
r[announcement.application]

团队已用 KMiri 在星绽（Asterinas）、BlueOS、DragonOS、Tock 和 X-Kernel 上开展测试，各内核接入的功能和测试范围有所不同。

对发现的安全问题，我们已向相应内核的上游仓库提交问题报告，或按项目安全政策通过邮件披露。本文暂不公开漏洞细节及其与具体内核的对应关系。

维护者可以保留精简测试，修复后用相同输入重跑，确认测试仍能走到原来的位置且不再报错。

## 用快照减少重复启动的开销
r[announcement.outlook]

逐步解释执行比直接运行慢。只改一次中断时机，也可能要重跑整个内核启动过程。团队正在开发快照机制，保存测试开始前的内核和解释器状态，让后续实验从同一处恢复，减少重复启动的等待时间。

## 相关成果
r[announcement.links]

代码仓库：【[通明湖中心 KMiri 项目](https://github.com/TongmingLAIC/KMiri-rs)】

[miri]: https://doi.org/10.1145/3776690
[aster-test]: https://github.com/KMiri-rs/asterinas/blob/41290f5bc5a58c4e9f8dbba5ba37137c3b58c978/test/initramfs/src/regression/memory/mmap/mmap_and_fork.c
[blue-c]: https://github.com/KMiri-rs/vivoblueos-kernel/blob/10a3355f1cb95420062996fab0cd151eab557e89/libs/librs/tests/linux_emulation_test/mqueue.c
[blue-cpp]: https://github.com/KMiri-rs/vivoblueos-kernel/blob/10a3355f1cb95420062996fab0cd151eab557e89/libs/librs/tests/newlib_c_cc/cpp_threads.cc
[tock-blink]: https://github.com/TongmingLAIC/KMiri-rs/blob/06b8b2f0647f635fa5105b1406594a05e06dfb01/user-programs/tock/blink.rs#L1-L8
[sync-cpp]: https://github.com/KMiri-rs/DragonOS/blob/ebc7848074bb9fc16f7d73786361fc00c97be5e8/user/apps/tests/dunitest/suites/normal/fdatasync.cc#L87-L97
[sync-rust]: https://github.com/TongmingLAIC/KMiri-rs/blob/06b8b2f0647f635fa5105b1406594a05e06dfb01/user-programs/dragonos/fdatasync.rs#L115-L129
[comparison]: https://github.com/TongmingLAIC/KMiri-rs/pull/488
