# 工程实践导读

| 正在处理的问题 | 从这里开始 |
| --- | --- |
| 要不要先提 RFC，接口或结构改了要提交哪些生成物，怎样避免发版时才发现冲突？ | [工程落地与演进](engineering-and-delivery.md) |
| 一条测试到底覆盖了哪一层，怎样证明老库可升级、真实宿主可用或性能有改善？ | [测试分层与实证尺度](testing-and-verification.md) |
| 同一个接口改动影响 SDK、Gateway、Desktop 和插件时，哪些端要一起交付，哪些另行跟踪？ | [跨端协同与界面演进](cross-surface-coordination.md) |

一个能串起三篇的例子是上下文准备回执。决定移除顶层解释字段后，作者既要重做消费端的生成物，又要拿实际重排结果核对 30 个候选去了哪里。业务结果复核正确之后，主干上的 Desktop 契约变动仍使合并需要重新验证。若正在决定要不要同时保留两个接口，可接着读[回执决策记录](../decisions/005-preparation-receipts.md)。[Issue #2235（CLOSED） · 回执方案定案][is-2235-c6399038216] [PR #2258（MERGED） · 三十个候选对账][pr-2258-c6516345810] [PR #2258（MERGED） · 主干推进后的冲突][pr-2258-c6519083281]

文中测试结果均注明历史对象或评审环境。`MERGED`、`CLOSED`、`OPEN` 是 2026 年 12 月 2 日快照中的原单状态。合入状态与一次特定构建的测试结果须分别读。[决策板块导读](../decisions/README.md)

[is-2235-c6399038216]: https://github.com/oceanbase/powercontext/issues/2235#issuecomment-6399038216 "AlexStocks · an absent Receipt does not imply that no fallback occurred."
[pr-2258-c6516345810]: https://github.com/oceanbase/powercontext/pull/2258#issuecomment-6516345810
[pr-2258-c6519083281]: https://github.com/oceanbase/powercontext/pull/2258#issuecomment-6519083281
