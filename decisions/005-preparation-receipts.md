# 005　用一张可选回执解释本次上下文准备

## 决策背景

`prepare` 选出内容时知道来源和遗漏原因，到 HTTP 边界却只剩准备结果。宿主和评测工具无法核对这一段文字来自哪个修订。与此同时，接口已有 `explain` 开关和顶层 `reason`，RFC 又设计了 `include_receipt`。同一次检索若触发多个回退，顶层单一原因怎么选，两套开关同时出现时听谁的，都需要公开决定。[PR #1435（MERGED）][pr-1435] [Issue #2218（CLOSED）][is-2218]

## 备选怎样收敛

实施 Issue 列出两条路。一条是保留顶层字段，先修订 RFC，约定并存、触发和归并语义。另一条是只保留回执入口，让每次检索的回退原因跟着本次证据走。AlexStocks 明确选择后者，并要求一起更新 OpenAPI、生成绑定、SDK、Desktop、Dify 和测试。与之相关的超时默认值、召回统计各自跟踪。后来 PsiACE 以实现已合入关闭了公共接口争议。[Issue #2235（CLOSED） · 回执方案定案][is-2235-c6399038216] [Issue #2218（CLOSED） · 接口争议结案][is-2218-c6571899594]

## 合入的行为

显式请求回执时，Server 用同一次执行的证据记录精确修订、检索路径、分组遗漏和最终字节关联，公开回执不复制正文。复核样本的 30 个候选里，8 个选中、8 个组装省略、14 个重排省略，真实响应也通过 OpenAPI 校验。 [PR #2258（MERGED）][pr-2258] [PR #2258（MERGED） · 三十个候选对账][pr-2258-c6516345810]

## 同一次执行如何供运维查看

随后 Dashboard 增加了独立的 Server 诊断存储，以便操作人员看到哪段候选文字在重排或预算组装中消失。这份存储保存原查询、分阶段文本和最终正文，尽力写入，按当前 Scope 权限和审计规则读取。它与公开的无正文回执可以同时存在。快照主干上诊断默认采集且永久保留，配置开关、保留上限和清理仍在开放的议题与 PR 中。[PR #2664（MERGED）][pr-2664] [Issue #2689（OPEN）][is-2689] [PR #2940（OPEN） · 保留策略反例][pr-2940-r6143756687] [主干的持久化与读取约定][src-1435-explainable-prepared-context-receipts]

## 允许失败的部分

回执构建失败或序列化超过 8192 字节时省略整张回执，保留准备结果。准备失败与取消照常传播。缺席不能断定没有检索回退。实施记录中的原话是，“Receipt 不证明宿主完成注入，也不证明模型读到、使用或受益于这些记忆。” [PR #2258（MERGED）][pr-2258] [Issue #2235（CLOSED）][is-2235]

[pr-1435]: https://github.com/oceanbase/powercontext/pull/1435
[is-2218]: https://github.com/oceanbase/powercontext/issues/2218
[is-2235-c6399038216]: https://github.com/oceanbase/powercontext/issues/2235#issuecomment-6399038216 "AlexStocks · an absent Receipt does not imply that no fallback occurred."
[is-2218-c6571899594]: https://github.com/oceanbase/powercontext/issues/2218#issuecomment-6571899594
[pr-2258]: https://github.com/oceanbase/powercontext/pull/2258
[pr-2258-c6516345810]: https://github.com/oceanbase/powercontext/pull/2258#issuecomment-6516345810
[pr-2664]: https://github.com/oceanbase/powercontext/pull/2664
[is-2689]: https://github.com/oceanbase/powercontext/issues/2689
[pr-2940-r6143756687]: https://github.com/oceanbase/powercontext/pull/2940#pullrequestreview-6143756687
[src-1435-explainable-prepared-context-receipts]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/rfcs/1435_explainable_prepared_context_receipts.md
[is-2235]: https://github.com/oceanbase/powercontext/issues/2235
