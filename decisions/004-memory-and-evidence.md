# 004　记忆可以独立演进，来源证据必须能按原版本读回

## 决策背景

早期一个 Scope 共用一条 Memory 演进线。改一条记忆也要写整份条目版本清单。另一个争议是怎样表达已过时、未核实或重要的内容。在质量讨论中，AlexStocks 要求先排除已失效或被替代的项，再作召回融合。质量最多在已入选的有界集合内调整顺序。来源权威性需要单独的证据契约。那次 Issue 形成的是设计输入，后来的 Atomic Memory 又调整了状态模型。[Issue #1590（CLOSED） · 质量排序范围](https://github.com/oceanbase/powercontext/issues/1590#issuecomment-5726415856) [PR #1809（MERGED） · 状态映射争议](https://github.com/oceanbase/powercontext/pull/1809#discussion_r4197793110)

## 否决了哪些连带改动

把每条记忆做成独立 Artifact 容易进一步推导出每条记忆各读各的 Source、各记一个消费游标。RFC 评审追问旧约束如何承接。frf12 在修订后明确，每条记忆可有自己的当前版本，Scope 仍只有一份 Source 日志和抽取进度。准备上下文继续沿用 Scope 的选择与授权规则。另一条未被采纳的捷径是让声明直接提高检索分或写权限。证据实现明确只记录可检查的事实。[PR #1809（MERGED） · 游标归属](https://github.com/oceanbase/powercontext/pull/1809#discussion_r4209424617) [PR #2004（MERGED）](https://github.com/oceanbase/powercontext/pull/2004)

## 拍板与迁移

每个事实、偏好或决定成为独立的 Atomic Memory，内容修订不可变，`active`、`forgotten`、`merged` 和 `retired` 属于另行管理的生命周期。检索用的当前投影可以重建。发布新记忆前重验读取依赖、证据、权限和游标，把记忆变更和 Source 进度一起提交。旧集合退出在线读写，迁移把能精确对应旧条目的引用转成确定的 Atomic 修订。只能指向整集合的关系另行归档。若会令必需的证据消失或改变尚未完成任务所固定的输入，则在写入前阻止迁移。[PR #1857（MERGED）](https://github.com/oceanbase/powercontext/pull/1857)

## 投影缺什么可以继续

可信适配器或部署配置声明 Source 的来源性质，声明绑定到精确的 Definition 版本和来源材料。声明缺失或不可验证时，投影给出中性的 `untrusted`、`unknown`。权威材料缺失、损坏，或数据库读取失败时，必须报错。hidb4ai 在一轮修订后仍复现了新注册带别名的 Definition 导致历史证据读取与重建失败。只测试新记忆能生成，会漏掉这种破坏历史的改动。[PR #2004（MERGED）](https://github.com/oceanbase/powercontext/pull/2004) [PR #2004（MERGED） · 历史证据重建](https://github.com/oceanbase/powercontext/pull/2004#pullrequestreview-5580958792)
