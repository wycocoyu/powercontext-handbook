# 评审导读

读一条打回意见，先找出**哪项承诺在什么输入下失效，谁观察到了什么结果**。主干的评审指南规定沿公开入口追到持久化或集成边界，治理文件规定由谁作正式决定。对照同一轮评审里的几条意见，才能看到作者被要求当场修哪些问题，哪些建议被留给后续变更。[主干评审指南][src-review] [主干治理约定][src-governance]

| 查阅目的 | 入口 |
| --- | --- |
| 判断一条意见应当阻塞、另记建议，还是缩小范围重开 | [阻塞与非阻塞的分界](blocking-vs-nonblocking.md) |
| 按模块找一次真实失败，以及复核要观察的结果 | [分模块踩坑清单](common-pitfalls.md) |
| 判断一次测试证明了哪个宿主、数据库或发布包的行为 | [测试分层与实证尺度](../practices/testing-and-verification.md) |

例如，Working Note 可以参与准备 Handoff，一到提交环节，SQLite 持久化却拒绝它的 Source 引用。评审据此要求修改。同一份评审还提到三个宿主没有暴露新的采集工具，允许补工具或收窄声明后另行跟踪。整份评审上的 `CHANGES_REQUESTED` 描述当时的合并意见，链接标签里的 `MERGED` 描述整单的最终去向。[PR #1949（MERGED）][pr-1949-r5488806778]

清单按反复出现的失效模式选例，讨论多的返工单会留下更多记录。行内评论、作者修订和正式评审各自标出当时能确认的事实。表格顺序不代表缺陷发生率。

[src-review]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/REVIEW.md
[src-governance]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/GOVERNANCE.md
[pr-1949-r5488806778]: https://github.com/oceanbase/powercontext/pull/1949#pullrequestreview-5488806778
