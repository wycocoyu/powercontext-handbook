# PowerContext 工程手册

这本手册写给修改、评审和维护 PowerContext 的人。它从项目的公开讨论回到源码，解释设计取舍的来由、修改行为所需的证据，以及跨模块问题该由谁核实。

**本手册仅供参考。** 处理当前变更时，以对应版本的源码行为和维护者最新公开决定为准。涉及正式评审或合并权限，另查项目治理与任命。[治理约定][src-governance] [模块维护名单][src-maintainers]

Claude、Codex 和 AGY 可从 [Agent 阅读入口](AGENTS.md)按任务先选两页。

## 全书导航

| 正在做什么 | 先看 | 接着查 |
| --- | --- | --- |
| 写新需求，决定是否先提 RFC | [工程落地与演进](practices/engineering-and-delivery.md#什么时候先写-rfc) | 对照[决策偏好总览](decisions/preferences-and-biases.md)中的相近取舍 |
| 提 PR 前，确定要补哪些测试 | [工程实践](practices/README.md) · [测试分层与实证尺度](practices/testing-and-verification.md) | 涉及多个调用端时，查[跨端协同](practices/cross-surface-coordination.md) |
| 评审 PR，决定是否要求修改 | [评审导读](review/README.md) · [阻塞与非阻塞的分界](review/blocking-vs-nonblocking.md) | 按改动的模块查[踩坑清单](review/common-pitfalls.md) |
| 改公开接口、准备迁移或发版 | [开发规范](rules/README.md) · [编码与接口契约](rules/coding-and-contracts.md) | 查[设计提案、公开文档与运维迁移](rules/docs-rfcs-and-ops.md)的验收依据 |
| 定位故障，确认哪一层能提供证据 | [系统结构图](domain/README.md) · [模块职责与开放问题](domain/system-boundaries.md) | 查[核心概念与状态不变量](domain/glossary-and-concepts.md)，区分准备、交付和接收 |

[决策导读](decisions/README.md)列出了每项决定的原始争议，也可以按问题直接读。

- 谁能批准或放行？[候选审批权](decisions/001-review-authority.md) · [Gateway 发送与释放](decisions/002-gateway-admission.md)
- 哪些数据要保留？[数据库接入与迁移](decisions/003-storage-and-migrations.md) · [记忆与来源证据](decisions/004-memory-and-evidence.md)
- 怎样确认准备和交接？[准备回执](decisions/005-preparation-receipts.md) · [Handoff 换窗](decisions/006-handoff-rollover.md)
- 谁管理进程和版本？[独立运维工具](decisions/007-desktop-ops.md) · [插件重载](decisions/008-plugin-reload.md)
- 设备由谁委派，检查点由谁提交？[Source 采集](decisions/009-source-collection.md)
- 缓存前缀值不值得复用，哪些内容能作证？[缓存前缀抽取](decisions/010-cached-prefix-extraction.md)
- 第 101 条还要不要比？[第七项偏好：限量前先确定承诺保留的集合](decisions/preferences-and-biases.md#七限量前先确定承诺保留的集合)

## 资料范围与读法

资料覆盖 `oceanbase/powercontext` 截至 **2026-12-02** 快照中可见的全部 **1,432 条拉取请求和 801 条议题**。从中建立了 738 条高信息量记录的索引，重点精读有争议、返工或明确决定的正文、正式评审、行内对话和结案留言，并沿讨论回查相关实现。全量是采集口径，文中案例是精选样本。案例数量不代表某类缺陷的发生率。

源码统一固定在上游主干提交 `07f419041a7a3a53d9671e44f1bb74069c19e38c`。源码链接指向这一版本，讨论链接定位到原单或具体发言。归档日的单据状态和固定提交的实现各有时间边界。[固定版本的项目说明][src-readme-cn] [固定版本的评审约定][src-review]

- **已合入**的拉取请求记录了被接受的改动。若合入的是设计提案，还需看实施与发布证据，才能承诺用户可用。
- **关闭未合入**的拉取请求保留了反例、放弃原因或拆分建议。**已关闭**的议题须读结案理由，它可能已修复，也可能被替代或延期。
- **开放**表示仍在讨论或评审。某个版本曾获批准、曾被要求修改，都只描述那一轮评审。正文会说明哪些发现已复核，哪些仍待决定。

[src-governance]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/GOVERNANCE.md
[src-maintainers]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/MAINTAINERS.md
[src-readme-cn]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/README_CN.md
[src-review]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/REVIEW.md
