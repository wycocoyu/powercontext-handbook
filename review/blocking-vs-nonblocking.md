# 阻塞与非阻塞的分界

一项发现要左右合并，通常得说明本次承诺支持什么、实际结果违反哪项约定，以及修订后怎样验证。严重程度写在行内意见里，正式评审结论写在对应提交上，最终合并或关闭记录在整单上。三个位置可能给出不同答案。[主干评审指南][src-review]

## 要求修改的证据长什么样

| 触发条件 | 历史反例 | 复核要看到什么 |
| --- | --- | --- |
| 状态与持久化副作用分离 | 真实 SQLite 抽取器暂停期间，取消已被受理。恢复执行后工作变成 `cancelled`，数据库却多了一条 Memory，Source 游标从 0 进到 1。[PR #2270（CLOSED，未合入）][pr-2270-d4420950465] | 在发布的同一事务核对取消与工作所有权，回读操作终态、产物和游标三者。只观察取消响应会漏掉后半段。 |
| 授权或版本前置条件失去约束力 | Gateway 曾在可确定未发送的重试中复用授权，策略变化要等第二次发送后才被发现。审批重试的另一例中，两个原因都返回 409，测试可能因为候选版本过期而通过，根本没有执行所有者检查。[PR #2307（MERGED）][pr-2307-d4422107624] [PR #2787（MERGED）][pr-2787-d4682935297] | 新发送要取得有效准入。审批则分别用已核实的同一所有者、其他所有者和过期版本，核对结果身份与错误码。[PR #2307（MERGED）][pr-2307-d4434179671] [PR #2787（MERGED）][pr-2787] |
| 保留承诺会丢真实记录 | 诊断清理的一个受审版本在同一 Scope 放入五行、要求保留两行，逐行分批后五行全删。另一组跨 Scope 的样本删掉了较新的行。正式评审记录了 SQLite 和 OceanBase 的过删结果。[PR #2940（OPEN）][pr-2940-d4763893151] [PR #2940（OPEN）][pr-2940-d4763893158] [PR #2940（OPEN）][pr-2940-r6143756687] | 逐条核对留下的身份与先后顺序。相同策略的预演和执行也应对上同一组记录。[PR #2940（OPEN）][pr-2940-d4763893164] |
| 测试消掉了它声称验证的时序 | 恢复评测承诺先发现 Scope 缺失，再初始化推理。离线夹具先清空模型配置，两个调用即使顺序写反也能通过。作者在行内回复中确认了原因。[PR #1894（MERGED）][pr-1894-d4254273961] | 保留原配置，只在供应方构造处设观察点。两条恢复入口都应报告 Scope 错误，观察点均未被触及。 |
| 升级承诺缺少一格证据 | 1.4.0 实包写出的库在三个后端均报未知基线，seekDB 还误报了原因。 | [按版本和后端验收](../practices/testing-and-verification.md#数据库用旧包制造历史用断点验证恢复)，核对旧引用、新写入、重启及错误分类。 [PR #2168（MERGED）][pr-2168-r5641652176] [PR #2168（MERGED）][pr-2168-d4370982026] |

表中失败属于对应受审提交。Gateway 后来已复核重试重新准入、释放前查有效期。 [PR #2307（MERGED）][pr-2307-d4436160484]

## 可以记录风险并继续的情形

**成本已经能算，错误结果尚无证据。** 给 5,000 条记录追加一条时，待审实现删了 5,000 行、插入 5,001 行。评审建议增量更新或解释预期规模，明示为 `Design note (non-blocking)`。同一人的正式打回针对的是清单注册后读不回来。若后来能测出违反延迟预算，可以凭新增证据重新定级。[PR #1717（CLOSED，未合入）][pr-1717-d4078336625] [PR #1717（CLOSED，未合入） · 正式打回的具体对象][pr-1717-r5286038716]

**另一个宿主也可能受益。** DSH 的显式写入修复在真实宿主、真实 Server 和脚本模型上复核后获批。评审同时点出 Pi 和 OpenCode 已有的差异，以 `Possible capability gap (non-blocking)` 留给后续。判断依据是当前 PR 的宿主和支持承诺。若当前已承诺的公开入口实际丢字段、写错对象，就应给出该入口的失败结果。[PR #2643（MERGED） · 获批时保留的能力差异][pr-2643-r5910446487] [PR #1949（MERGED）][pr-1949-r5488806778]

**缺口在声明之外，先把声明写准。** 新版 DSH 的更新标志与已验收版不同，会进入手动更新。行内评审指出文档已将验收范围限定到旧版，因而允许另跟新版。扩大发布说明之前，要补上新版宿主的运行证据。[PR #2614（MERGED）][pr-2614-d4552828008]

## 谁能正式阻塞

任何贡献者都可以复现问题、写行内意见或建议由负责人判断。按固定主干的治理文件，只有**受影响模块的负责人**可以提出或撤销正式阻塞评审，并须公开理由。常规合并需有相应领域授权者批准、通过检查，作者不能自批。最终由拥有该范围合并权限的 Maintainer 执行。跨模块争议经协调仍无共识时交 PMC。查任命以维护名单为准，不能用今天的名单倒推早期发言在当时的权限。[治理文件][src-governance] [模块维护名单][src-maintainers]

## 何时关闭重开

Work Ledger 在关闭建议时改了 141 个文件，累计 11 次正式打回，38 条线程中有 36 条未解决。单节点默认仍走旧调度，查不到账本，取消与记忆发布仍会分离。模型调用移出事务、发布时核实产物和状态，可先独立交付。 [PR #2270（CLOSED，未合入）][pr-2270-c6848331508] [PR #2270（CLOSED，未合入）][pr-2270-d4420950465]

六份拆分是建议顺序，先准备与发布，再拆限流、定时表达式和账本等。原单已关闭未合入。拆单依据是默认用户能独立得到什么，线程数没有固定门槛。 [PR #2270（CLOSED，未合入）][pr-2270-c6848331508] [PR #2270（CLOSED，未合入）][pr-2270-c6848428380]

[src-review]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/REVIEW.md
[pr-2270-d4420950465]: https://github.com/oceanbase/powercontext/pull/2270#discussion_r4420950465
[pr-2307-d4422107624]: https://github.com/oceanbase/powercontext/pull/2307#discussion_r4422107624
[pr-2787-d4682935297]: https://github.com/oceanbase/powercontext/pull/2787#discussion_r4682935297
[pr-2307-d4434179671]: https://github.com/oceanbase/powercontext/pull/2307#discussion_r4434179671
[pr-2787]: https://github.com/oceanbase/powercontext/pull/2787
[pr-2940-d4763893151]: https://github.com/oceanbase/powercontext/pull/2940#discussion_r4763893151
[pr-2940-d4763893158]: https://github.com/oceanbase/powercontext/pull/2940#discussion_r4763893158
[pr-2940-r6143756687]: https://github.com/oceanbase/powercontext/pull/2940#pullrequestreview-6143756687
[pr-2940-d4763893164]: https://github.com/oceanbase/powercontext/pull/2940#discussion_r4763893164
[pr-1894-d4254273961]: https://github.com/oceanbase/powercontext/pull/1894#discussion_r4254273961
[pr-2168-r5641652176]: https://github.com/oceanbase/powercontext/pull/2168#pullrequestreview-5641652176
[pr-2168-d4370982026]: https://github.com/oceanbase/powercontext/pull/2168#discussion_r4370982026
[pr-2307-d4436160484]: https://github.com/oceanbase/powercontext/pull/2307#discussion_r4436160484
[pr-1717-d4078336625]: https://github.com/oceanbase/powercontext/pull/1717#discussion_r4078336625
[pr-1717-r5286038716]: https://github.com/oceanbase/powercontext/pull/1717#pullrequestreview-5286038716 "PsiACE · Please fix the manifest registration/readback failure. The versioning and write-cost comments are design notes."
[pr-2643-r5910446487]: https://github.com/oceanbase/powercontext/pull/2643#pullrequestreview-5910446487 "hidb4ai · this is pre-existing and does not block this DSH fix."
[pr-1949-r5488806778]: https://github.com/oceanbase/powercontext/pull/1949#pullrequestreview-5488806778
[pr-2614-d4552828008]: https://github.com/oceanbase/powercontext/pull/2614#discussion_r4552828008
[src-governance]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/GOVERNANCE.md
[src-maintainers]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/MAINTAINERS.md
[pr-2270-c6848331508]: https://github.com/oceanbase/powercontext/pull/2270#issuecomment-6848331508
[pr-2270-c6848428380]: https://github.com/oceanbase/powercontext/pull/2270#issuecomment-6848428380
