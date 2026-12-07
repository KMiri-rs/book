---
name: document-style
description: Apply KMiri repository documentation conventions when creating or editing Markdown documentation, especially section anchors and permanent source links.
---

# KMiri 文档写作约定

在 book 文档仓库新增或修改 Markdown 文档时，遵循以下格式要求。

## 标题锚点

- 文档只允许第一个主标题（`#`）不带显式锚点。
- 其余标题，包括二级及更深层标题，都要在标题下一行添加 `r[english.summary]` 格式的锚点。
- 锚点使用英文小写词组，以点分隔层级，简短概括该节内容；同一文档内不得重复。
- 文内链接使用对应锚点，例如 `[页表模型](#r-core.page-table)`。不要只给部分章节添加锚点。

## 源码永久链接

- 源代码、配置、测试等仓库文件引用必须固定到具体 Git commit，不得使用 `main`、`master`、分支名或 tag 作为源码版本。
- 在正文中使用 Markdown 引用式链接 `[说明文字][source-id]`，并在文档末尾集中定义 `[source-id]: https://github.com/<org>/<repo>/blob/<commit>/<path>#Lx-Ly`。
- 尽量标注相关行号范围；若行号容易变动或指向文件整体，也可省略行号，但 commit hash 必须保留。
- 同一仓库内的源码链接应固定到本次核对的提交；跨仓库引用也应固定到对应仓库的具体提交。更新文档时，核实链接所用提交包含被引用实现。
- issue、PR、设计文档等非源码页面不属于源码路径，可使用其稳定页面链接；不要把它们写成源码永久链接。

## 修改时的核对

- 修改已有文档时，检查旧链接是否仍指向正确实现，并更新过时的提交 hash 和行号。
- 检查所有非主标题都有锚点、锚点唯一、引用链接有定义，且源码 URL 中没有分支名。

## 小节与标题用语

- 文档需要单独列出实现源码时，统一使用标题“源代码”（例如折叠区的 `<summary>源代码</summary>`），不要混用“相关源码”“实现代码”等名称。
- 标题不添加“一、”“二、”等序号；使用能概括内容的标题和锚点组织层次。

## 提交标题

提交 book 文档改动时，标题使用 `src 子目录: 改动` 格式。scope 根据文件路径确定：

- `src/a.md`：用文件名作为 scope，例如 `a: xxx`。
- `src/a/b.md`：用直接父目录作为 scope；新增文件时写成 `a: add b`。
- `src/a/b/c.md`：用文件所在的直接父目录作为 scope，并在改动说明中标出文件名，例如 `b: xx on c`。

标题简洁描述实际改动；多个文件涉及不同子目录时，选能概括主要改动的 scope。
