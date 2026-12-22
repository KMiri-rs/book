# 检查能力与错误模型

## 继承自 Miri 的检查项

● 越界访问、释放后使用，以及其他无效内存访问。

● 不满足要求的内存对齐。

● 非法使用未初始化数据。

● 无效类型值，例如不符合 bool 或枚举取值要求的数据。

● 指针来源与访问有效性检查，以及所选借用模型下的别名检查。

● 数据竞争检查。

## KMiri 扩展检查项

- [内存记账](core-design/kernel-allocation.md)检查页帧状态、对象边界、释放和复用。有布局的释放接口还核对大小和对齐。
- [页表和 TLB](core-design/kernel-page-tables.md)在启用缓存时检查过期翻译的实际使用。命中已回收的旧页帧会报 UB，其他过期表项可以只产生警告。
- [DMA](core-design/kernel-mmio-dma.md)检查设备访问范围、方向以及与 CPU 的数据竞争。机器带地址转换时，设备访问内核没交出的地址会被拦下并报告。设备读未初始化内存当前会报告 unsupported。
- [上下文与每 CPU 状态](core-design/kernel-interface-semantics.md#r-ifs.context)：切到一个栈已被释放的上下文、释放正在运行的上下文的栈，都报 UB。

## 可检测性边界

只对实际执行的路径和启用的检查做结论。页表写入不会触发全局映射不变量证明。用户程序的步骤文件能使内核执行自己的系统调用与缺页处理路径，用户程序的机器指令不执行。

## 错误报告与定位

先区分 UB、警告、unsupported、原语用法错、内核 panic 与解释器内部错误，各种标题的含义见[报错](core-design/kernel-interface-semantics.md#r-ifs.errors)。保留首条诊断、调用栈、涉及的地址或分配、执行线程及可用的 CPU 与事件信息。沿栈回查原生操作、移植层参数和机器配置，确认错误来自哪一层。复现所需的参数与日志见[运行与调试](running-and-debugging.md)。
