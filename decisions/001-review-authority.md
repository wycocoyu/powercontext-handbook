# 001　谁能把候选内容变成正式修订

## 决策背景

一份早期说明把“模型可以提交候选”写成了“模型不能批准自己”。报告人在默认可信的本地部署看到，MCP 同时提供提交和批准工具。这牵涉到两项不同的承诺。候选内容要经过一次独立的批准操作才能发布，这可以从存储结果验证。批准者一定是另一个人，则要看身份、凭据和授权怎样配置。[Issue #1391（CLOSED）][is-1391]

## 讨论过的办法

一种办法是从面向代理的 MCP 工具中移除批准能力，或者由 Server 强制分离提交人和审批人。这样会改变已有授权调用者的能力，而且单独隐藏 MCP 工具仍解释不了 HTTP 调用者的权限。报告人留下这个选择给维护者，先单独提交了两边都需要的修正，为写操作加上 MCP 注解，让支持确认提示的宿主能向用户说明动作。[PR #1392（MERGED）][pr-1392] [Issue #1391（CLOSED） · 方案选择][is-1391-c6294836641]

## 拍板与依据

团队选择修正文档并用验收用例固定实际行为。启用授权时，Server 检查 `scope.review`。有此权限的代理可以另行批准自己提交的候选。需要独立人工审批的部署，要分开身份，把审批凭据留在代理环境之外。测试同时覆盖无权调用、拒绝后重新提交、获批产物的读回，以及同一身份获得授权后成功批准。PsiACE 最终按“文档和 MCP 注解已经与授权契约对齐”结案（原评意译）。[PR #2041（MERGED）][pr-2041] [Issue #1391（CLOSED） · 维护者结案][is-1391-c6571888626-q1]

## 后来的提案与适用边界

在受审提交 `8eff5793`，Scope 自动批准仍是开放提案。默认类型列表为空，管理员可为指定 Scope 选入例行生成的 Experience 或 Skill。评审要求先解决 Desktop 契约冲突，将缺少独立效果验证列为非阻塞设计意见。此后作者报告已同步主干、重生成清单，并用安装包复核 13 项 Desktop HTTP 操作。截至归档，该回报来自作者，整单仍开放。[PR #2936（OPEN） · 该轮合并条件与设计意见][pr-2936-r6143829127] [PR #2936（OPEN） · 作者后续装包复核][pr-2936-c7343358398]

## 谁批准什么

| 对象 | 谁作决定 | 凭什么生效 |
| --- | --- | --- |
| Server 制品候选 | 有 `scope.review` 的身份 | 对候选另行批准，可与提交者同一身份。[Issue #1391（CLOSED） · 结案依据][is-1391-c6571888626] |
| pc-mate 社区外发 | 配置的维护者 | 批准一条持久保存的待发动作，绑定目标、确切正文和当时的 case 版本。控制器发送前复核，结果未知时停止自动重发。[待发动作核对][src-outbox-l242] |
| 确认问题已解决 | 由报告人确认并提供证据 | 控制器从实际来信读取版本、环境、观察结果与证据引用。PR 合入只记为进展。[批准与结案流程][src-pc-mate-readme-l71] |

固定版 pc-mate 只能提出只读代码方案。默认 `observe` 模式连确认命令也不执行。模型看到的标题和历史对话都不能替代当事人发出的命令。在实施 PR 的 `c59dc78f` 一轮，评审确认先前四项已修，同时仍要求修改复发案件等其他问题。[PR #2921（MERGED） · 命令取自真实来信][pr-2921-d4741468726] [PR #2921（MERGED） · 分轮复核][pr-2921-r6143754185] [默认模式与代码提案][src-pc-mate-readme-l18]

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
