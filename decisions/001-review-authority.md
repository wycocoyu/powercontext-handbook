# 001　谁能把候选内容变成正式修订

## 决策背景

早期说明称模型不能自批，可信本地部署却同时暴露提交与批准工具。存储能证明发生了审批，独立的人类身份要由部署凭据保证。 [Issue #1391（CLOSED）][is-1391]

## 讨论过的办法

隐藏 MCP 批准工具会影响已授权代理，HTTP 仍可调用。先为写操作补宿主可显示的确认注解。 [PR #1392（MERGED）][pr-1392] [Issue #1391（CLOSED） · 方案选择][is-1391-c6294836641]

## 拍板与依据

显式审批检查 `scope.review`。获权的同一身份可以批准自己的提案。要求人工独立审批时应分开身份和凭据。验收覆盖无权调用、拒绝后再提、批准与读回。 [PR #2041（MERGED）][pr-2041] [Issue #1391（CLOSED） · 维护者结案][is-1391-c6571888626-q1]

## 后来的提案与适用边界

12-02，自动审批在 `8eff5793` 仍待审。该轮须先解 Desktop 契约冲突，独立效果验证列为非阻塞。作者随后报告用安装包核对了 13 项 Desktop HTTP 操作。12-03 主干合入后，Experience 与 Skill 各有一份默认空的 Scope 白名单。名单内新生成的 Experience（含定时孵化）或从获批 Experience 生成的新 Skill，可在创建事务内通过审批并记录 `auto_approved_by`。启用访问控制时，审批主体须有 `scope.review` 及证据读取权，事务内无法确认权限或所有权仍待审。已有候选、手工提案、替换、导入、Dream 和直接从 Source 生成的 Skill 仍走显式审批。安装、执行和独立效果验证各需另证。 [PR #2936（MERGED） · 12-05 增量][v3-pr-2936] [配置与排除项][v3-configuration-md-l587-l598] [PR #2936（OPEN） · 12-02 受审，该轮合并条件与设计意见][pr-2936-r6143829127] [PR #2936（OPEN） · 12-02 受审，作者后续装包复核][pr-2936-c7343358398]

## 谁批准什么

| 对象 | 谁作决定 | 凭什么生效 |
| --- | --- | --- |
| Server 制品候选 | 显式审批身份或获准的后台主体 | 显式审批可由同一获权身份完成。按 Scope 配置的自动路径、适用来源及例外见上节。 [Issue #1391（CLOSED） · 结案依据][is-1391-c6571888626] |
| pc-mate 写 GitHub issue、评论或标签 | 配置的维护者 | 批准绑定目标、正文与 case 版本，控制器复核后发送。发送结果未知时停止自动重发。 [动作授权][v3-readme-md-l45-l71] [待发动作核对][src-outbox-l242] |
| 确认问题已解决 | 当前渠道中配置的真人维护者 | 报告人可提供版本、环境、结果与证据。两版命令入口均据渠道名单核身，再按案件版本提交。PR 合入只记进展。 [旧入口已限制身份][v3-app-rs-l681-l694] [现行结案入口][v3-app-rs-l919-l956] [按渠道核身份][v3-app-rs-l1206-l1214] [批准与结案流程][src-pc-mate-readme-l71] |
| pc-mate 为成果开 PR | 部署启用开关并指定提交账号 | 已实施且推送的分支可开 PR、邀请评审。该操作无需逐条外发审批，不授予自批或合并权。 [PR #3042（MERGED） · 12-05 增量][v3-pr-3042] |

12-02 版本仅提出只读代码方案，命令须取自真实来信。在 `c59dc78f` 复核时四项已修，复发案件仍被要求修改。12-05 默认 observe 不回复，也不执行确认。获准任务在 `operator.enabled` 开启时可在专属工作树实施。response 允许明确点名的获准请求实施，推断请求要在 auto 模式才可实施。自定义 intent 留名后按 other 处理。已标送达的回复不会因残留待发文件而在下轮再发。 [PR #2981（MERGED） · 12-05 增量][v3-pr-2981] [委派条件][v3-readme-md-l364-l374] [意图配置][v3-readme-md-l473-l481] [投递标记][v3-mailbox-rs-l67-l96] [PR #2921（MERGED） · 命令取自真实来信][pr-2921-d4741468726] [PR #2921（MERGED） · 分轮复核][pr-2921-r6143754185] [默认模式与代码提案][src-pc-mate-readme-l18]

另一份文档 RFC 在 `dccb8ce9` 改提由部署授权、脱敏后外发，评审提醒其 PR 描述仍是早期逐项审批方案。这一轮只改设计文字，不能据此为固定版程序打开外发。[PR #2919（OPEN） · 开放 RFC 的后期修订][pr-2919-r6143626355]

[is-1391]: https://github.com/oceanbase/powercontext/issues/1391
[pr-1392]: https://github.com/oceanbase/powercontext/pull/1392
[is-1391-c6294836641]: https://github.com/oceanbase/powercontext/issues/1391#issuecomment-6294836641
[pr-2041]: https://github.com/oceanbase/powercontext/pull/2041
[is-1391-c6571888626-q1]: https://github.com/oceanbase/powercontext/issues/1391#issuecomment-6571888626 "PsiACE · align the approval documentation and MCP annotations with the implemented authorization contract."
[pr-2936-r6143829127]: https://github.com/oceanbase/powercontext/pull/2936#pullrequestreview-6143829127
[pr-2936-c7343358398]: https://github.com/oceanbase/powercontext/pull/2936#issuecomment-7343358398
[is-1391-c6571888626]: https://github.com/oceanbase/powercontext/issues/1391#issuecomment-6571888626
[src-outbox-l242]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/pc-mate/src/outbox.rs#L242-L275
[src-pc-mate-readme-l71]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/pc-mate/README.md#L71-L83
[pr-2921-d4741468726]: https://github.com/oceanbase/powercontext/pull/2921#discussion_r4741468726
[pr-2921-r6143754185]: https://github.com/oceanbase/powercontext/pull/2921#pullrequestreview-6143754185
[src-pc-mate-readme-l18]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/pc-mate/README.md#L18-L52
[pr-2919-r6143626355]: https://github.com/oceanbase/powercontext/pull/2919#pullrequestreview-6143626355
[v3-pr-2936]: https://github.com/oceanbase/powercontext/pull/2936
[v3-configuration-md-l587-l598]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/docs/en/docs/operate/configuration.md#L587-L598
[v3-readme-md-l45-l71]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/pc-mate/README.md#L45-L71
[v3-app-rs-l681-l694]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/pc-mate/src/app.rs#L681-L694
[v3-app-rs-l919-l956]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/pc-mate/src/app.rs#L919-L956
[v3-app-rs-l1206-l1214]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/pc-mate/src/app.rs#L1206-L1214
[v3-pr-3042]: https://github.com/oceanbase/powercontext/pull/3042
[v3-pr-2981]: https://github.com/oceanbase/powercontext/pull/2981
[v3-readme-md-l364-l374]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/pc-mate/README.md#L364-L374
[v3-readme-md-l473-l481]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/pc-mate/README.md#L473-L481
[v3-mailbox-rs-l67-l96]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/pc-mate/src/supervisor/mailbox.rs#L67-L96
