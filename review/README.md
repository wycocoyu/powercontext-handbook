# 评审导读

先写明哪种输入违反了本次承诺、应到哪一层复核。正式评审权限按治理文件判断。 [主干评审指南][src-review] [主干治理约定][src-governance]

| 查阅目的 | 入口 |
| --- | --- |
| 判断一条意见应当阻塞、另记建议，还是缩小范围重开 | [阻塞与非阻塞的分界](blocking-vs-nonblocking.md) |
| 按模块找一次真实失败，以及复核要观察的结果 | [分模块踩坑清单](common-pitfalls.md) |
| 判断一次测试证明了哪个宿主、数据库或发布包的行为 | [测试分层与实证尺度](../practices/testing-and-verification.md) |

Working Note 能参与准备 Handoff，SQLite 提交却拒绝 Source 引用，须修。同次评审指出其他三端缺采集工具，允许收窄声明并另跟。该轮打回与整单合入分别记录。 [PR #1949（MERGED）][pr-1949-r5488806778]

[src-review]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/REVIEW.md
[src-governance]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/GOVERNANCE.md
[pr-1949-r5488806778]: https://github.com/oceanbase/powercontext/pull/1949#pullrequestreview-5488806778
