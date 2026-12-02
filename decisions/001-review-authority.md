# 001　谁能把候选内容变成正式修订

## 决策背景

一份早期说明把“模型可以提交候选”写成了“模型不能批准自己”。报告人在默认可信的本地部署看到，MCP 同时提供提交和批准工具。这牵涉到两项不同的承诺。候选内容要经过一次独立的批准操作才能发布，这可以从存储结果验证。批准者一定是另一个人，则要看身份、凭据和授权怎样配置。[Issue #1391（CLOSED）](https://github.com/oceanbase/powercontext/issues/1391)

## 讨论过的办法

一种办法是从面向代理的 MCP 工具中移除批准能力，或者由 Server 强制分离提交人和审批人。这样会改变已有授权调用者的能力，而且单独隐藏 MCP 工具仍解释不了 HTTP 调用者的权限。报告人留下这个选择给维护者，先单独提交了两边都需要的修正，为写操作加上 MCP 注解，让支持确认提示的宿主能向用户说明动作。[PR #1392（MERGED）](https://github.com/oceanbase/powercontext/pull/1392) [Issue #1391（CLOSED） · 方案选择](https://github.com/oceanbase/powercontext/issues/1391#issuecomment-6294836641)

## 拍板与依据

团队选择修正文档并用验收用例固定实际行为。启用授权时，Server 检查 `scope.review`。有此权限的代理可以另行批准自己提交的候选。需要独立人工审批的部署，要分开身份，把审批凭据留在代理环境之外。测试同时覆盖无权调用、拒绝后重新提交、获批产物的读回，以及同一身份获得授权后成功批准。PsiACE 最终按“文档和 MCP 注解已经与授权契约对齐”结案（原评意译）。[PR #2041（MERGED）](https://github.com/oceanbase/powercontext/pull/2041) [Issue #1391（CLOSED） · 维护者结案](https://github.com/oceanbase/powercontext/issues/1391#issuecomment-6571888626 "PsiACE · align the approval documentation and MCP annotations with the implemented authorization contract.")

## 后来的提案与适用边界

按 Scope 为例行生成的 Experience 或 Skill 打开自动发布，是后来另提的策略。hidb4ai 把两个问题分开处理。Desktop 生成契约和主干冲突，需在合并结果上验证。管理员主动开启与“经独立效果验证才批准”之间的差距则是非阻塞的设计意见，原需求中未做的部分要另行跟踪或修订验收范围。截至快照，该实现仍在评审。此案说明 Server 掌握的是发布与授权规则，宿主提示、模型建议和管理员的策略选择各有明确效力。[PR #2936（OPEN） · 合并条件与非阻塞意见](https://github.com/oceanbase/powercontext/pull/2936#pullrequestreview-6143829127 "hidb4ai · Please track those requirements separately or explicitly revise the issue's acceptance scope.")
