# PowerContext 工程手册

本手册用 PowerContext 的公开争议与源码说明设计取舍、模块职责和验收条件。

当前变更按所用版本的源码、维护者决定和项目治理处理。正式评审权限查维护名单。 [治理约定][src-governance] [模块维护名单][src-maintainers]

Claude、Codex 和 AGY 可从 [Agent 阅读入口](AGENTS.md)按任务先选两页。

## 全书导航

| 正在做什么 | 先看 | 接着查 |
| --- | --- | --- |
| 写新需求，决定是否先提 RFC | [工程落地与演进](practices/engineering-and-delivery.md#什么时候先写-rfc) | 对照[决策偏好总览](decisions/preferences-and-biases.md)中的相近取舍 |
| 提 PR 前，确定要补哪些测试 | [工程实践](practices/README.md) · [测试分层与实证尺度](practices/testing-and-verification.md) | 涉及多个调用端时，查[跨端协同](practices/cross-surface-coordination.md) |
| 评审 PR，决定是否要求修改 | [评审导读](review/README.md) · [阻塞与非阻塞的分界](review/blocking-vs-nonblocking.md) | 按改动的模块查[踩坑清单](review/common-pitfalls.md) |
| 改公开接口、准备迁移或发版 | [开发规范](rules/README.md) · [编码与接口契约](rules/coding-and-contracts.md) | 查[设计提案、公开文档与运维迁移](rules/docs-rfcs-and-ops.md)的验收依据 |
| 定位故障，确认哪一层能提供证据 | [系统结构图](domain/README.md) · [模块职责与开放问题](domain/system-boundaries.md) | 查[核心概念与状态不变量](domain/glossary-and-concepts.md)，区分准备、交付和接收 |

按争议查十项决定，见[决策导读](decisions/README.md#决策记录)。

- 第 101 条还要不要比？[第七项偏好：限量前先确定承诺保留的集合](decisions/preferences-and-biases.md#七限量前先确定承诺保留的集合)

## 资料范围与读法

**12-02 全量采集。** 截至 2026-12-02 共采集 1,432 条拉取请求和 801 条议题，其中 738 条建立了高信息量索引。正文精选争议、修订和结案样本，频次不能推算缺陷发生率。

**12-05 定向增量。** 原文源码固定在 `07f419041a7a3a53d9671e44f1bb74069c19e38c`。2026-12-05 按主干 `bb7cedf2d` 核对新增行为，Antigravity 另查开放 PR 的 `489ca7d09`。历史评审按受审版本读。 [PR #3058（MERGED） · 12-05 增量][v3-pr-3058] [PR #2876（OPEN） · 12-05 增量][v3-pr-2876] [固定版本的项目说明][src-readme-cn] [固定版本的评审约定][src-review]

- **MERGED** 表示接受该次改动。设计 RFC 的可用性另查实现与发行版本。
- **CLOSED** 的 PR 关闭未合入。Issue 的关闭原因须读结案留言。
- **OPEN** 表示相应日期仍待决定。单次批准或打回只针对那一轮提交。

[src-governance]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/GOVERNANCE.md
[src-maintainers]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/MAINTAINERS.md
[src-readme-cn]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/README_CN.md
[src-review]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/REVIEW.md
[v3-pr-3058]: https://github.com/oceanbase/powercontext/pull/3058
[v3-pr-2876]: https://github.com/oceanbase/powercontext/pull/2876
