# 终端与 16550 UART

KMiri 的 UART 面向自动化内核测试，提供脚本化串口输入/输出与中断。状态符号：√ 已实现，- 未实现，× 不属于 KMiri 目标。

## 功能清单

r[kernel-terminal-uart.features]

| 子项 | 状态 | 范围与限制 |
| --- | :---: | --- |
| 16550 常用寄存器与配置的寄存器位移 | √ | 仅支持模型接受的访问大小和整数类型。 |
| MMIO 与端口访问 | √ | `base_addr` 对应内存窗口，`port_base` 选择 x86 端口访问，例如 COM1 的 `0x3f8`。 |
| THR 字节输出到 stdout | √ | 写入即输出；不模拟真实发送 FIFO/baud 时序。 |
| 配置脚本输入及 prompt 后虚拟延迟投递 | √ | 可按已发送文本与延迟安排后续字节。 |
| 接收 FIFO、触发级别与收发中断 | √ | 中断线需配置连接至 PLIC；按模型状态生成 level IRQ。 |
| 常见状态寄存器与读写回寄存器 | √ | 依据实现中的 reset/default 行为。 |
| 真实交互终端、baud-rate 精确时序 | - | 当前是 stdout 和脚本输入，不是完整 tty/pty 仿真。 |
| 完整的串口线路与 modem 时序 | - | 寄存器读写由 `vm-superio` 的 Serial 和 KMiri 的适配逻辑处理。 |
| 完整串口芯片/所有 UART 变体 | × | 只提供 16550 兼容子集。 |

## 源代码

r[kernel-terminal-uart.sources]

[KMiri 16550 UART 模型][uart-code]、[设备总线与 UART 注册][bus-code]、[KMiri 配置项][config-code]

[uart-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/uart16550.rs
[bus-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/bus.rs
[config-code]: https://github.com/KMiri-rs/KMiri/blob/4fd57508a4be87eb84c93a83fd48ec03a07d0e46/src/mirch/config_toml.rs
