# 开发规范导读

项目已有贡献、编码和评审规则。本章只收历史评审里影响过实现或验收的约定。失败响应是否允许重试、显式空参数是否应让发布检查失败，都能在原线程里找到判据。日常命令、格式和任命以主干文件为准。[贡献与编码约定][src-agents] [评审指南][src-review]

| 要做的改动 | 先查哪份依据 |
| --- | --- |
| 改接口映射、并发写入、路径、日志、插件设置或生成工具 | [编码与接口契约](coding-and-contracts.md)，按调用方下一步该怎么做来检查改动 |
| 提议公开行为、改双语文档、准备版本发布或迁移已有数据库 | [设计提案、公开文档与运维迁移](docs-rfcs-and-ops.md)，按已接受、已实现、已发布分别找证据 |

有些习惯只在特定入口成立。比如显式传入空基线必须让历史比对失败，而省略该选项仍可运行本地自检。判断是否适用，先看究竟是哪个调用者提出了哪项保证，再查评审中保留下来的对照样本。[PR #2713（MERGED）][pr-2713-d4624292819]

[src-agents]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/AGENTS.md
[src-review]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/REVIEW.md
[pr-2713-d4624292819]: https://github.com/oceanbase/powercontext/pull/2713#discussion_r4624292819
