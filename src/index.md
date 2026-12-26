# KMiri 设计文档

KMiri 是基于 Miri 的 Rust 内核执行与检查环境：为选定的内核操作提供解释器能够理解的执行语义，并检查相关 Rust 执行中的未定义行为。

## 目录

- [引言](./intro.md)
- [系统总览](./overview.md)
- [设计目标与原则](./goals-and-principles.md)
- [支持范围](./support-scope.md)
- [核心设计](./core-design.md)
- [检查能力与错误模型](./checking-and-error-model.md)
- [实现细节](./implementation.md)
- [运行与调试](./running-and-debugging.md)
- [评估](./evaluation.md)
- [局限性与未来工作](./limitations-and-future-work.md)
- [附录](./appendix.md)

## 感谢

KMiri 项目由 [北京通明湖信息技术应用创新中心][tlaic] 赞助支持。

<img src="./images/tlaic.svg" alt="tlaic" width="200">

[tlaic]: https://tlaic.ac.cn/
