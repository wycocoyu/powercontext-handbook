# 决策偏好与方案选择倾向

PowerContext 曾在首次启动时为用户选择 SQLite，也曾在已有 SQLite 库无法确认兼容时拒绝启动。首次运行时，用户还没有选库。库里一旦有了数据，启动成功就必须意味着用户仍能访问原来的数据。下面六项取舍都按同一尺度来读，先确定调用者已经获得什么承诺，再看这次改动会不会改变它。[Issue #992（CLOSED） · 首次与已有安装](https://github.com/oceanbase/powercontext/issues/992#issuecomment-4762461256 "wayyoungboy · fail clearly instead of silently switching to a fresh SQLite database.") [PR #2286（MERGED） · 快照准入与平台边界](https://github.com/oceanbase/powercontext/pull/2286#pullrequestreview-5692193445)

## 一、把有约束力的决定交给掌握事实的一方

在模型调用中，Core 拥有授权、策略和准入所需的状态，Gateway 接触真正的上游连接。把规则写在 Gateway 很方便，却可能出现 Core 检查 A、传输实际发往 B 的情况。团队让 Core 对最终载荷和目标作决定，Gateway 在实际发送和放行响应时执行。领域规则属于 Runtime 或相应 Artifact 服务。“传输层仍承担领域规则”的历史汇总单至快照仍开放，其中的架构建议要与已修复的具体错误分别判断。[PR #2630（MERGED）](https://github.com/oceanbase/powercontext/pull/2630) [Issue #2085（OPEN） · 分项进度](https://github.com/oceanbase/powercontext/issues/2085#issuecomment-6678661105) [主干对领域规则归属的规定](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/AGENTS.md)

这项偏好有明确限度。Server 能决定谁有权批准候选，却不能从一个 API 调用推断屏幕前有人。团队保留持有 `scope.review` 的自动调用者，给 MCP 增加供宿主显示的注解，由需要人工独立审批的部署隔离凭据。相反，只有宿主知道窗口是否真的打开，Handoff 的接受也只能由接收方在现场核验。新增一种约束时，应先指出谁能观察并强制它。[Issue #1391（CLOSED） · 维护者结案](https://github.com/oceanbase/powercontext/issues/1391#issuecomment-6571888626 "PsiACE · align the approval documentation and MCP annotations with the implemented authorization contract.") [PR #2041（MERGED）](https://github.com/oceanbase/powercontext/pull/2041) [PR #1783（MERGED） · 接收与恢复](https://github.com/oceanbase/powercontext/pull/1783#discussion_r4237471930)

## 二、看降级会失去哪项保证，再决定能否继续

| 出错的位置 | 历史选择 | 放行的边界 |
| --- | --- | --- |
| 初装时缺嵌入式数据库依赖 | 可以为尚未选库的用户选择 SQLite，公开实际后端和相关限制 | 环境文件也算显式选择。已有库不可用时，静默换成空库会让数据看起来消失。[PR #993（MERGED） · 配置与健康接口修订](https://github.com/oceanbase/powercontext/pull/993#issuecomment-4774833822) [Issue #992（CLOSED） · 首次与已有安装](https://github.com/oceanbase/powercontext/issues/992#issuecomment-4762461256 "wayyoungboy · fail clearly instead of silently switching to a fresh SQLite database.") |
| 生成解释回执失败 | 可省略回执，返回原本可以交付的上下文 | 诊断是可选项。原始准备错误与取消仍传播，调用方也不能据回执缺席断言没有检索回退。[Issue #2235（CLOSED） · 回执方案定案](https://github.com/oceanbase/powercontext/issues/2235#issuecomment-6399038216 "AlexStocks · an absent Receipt does not imply that no fallback occurred.") |
| 一个插件提供不了某段上下文 | 可交付其他片段，并留下该段缺席的原因 | 用户直接请求查看或搜索该插件内容时，返回不可用。调用对象变了，成功的含义也变了。[PR #2659（MERGED）](https://github.com/oceanbase/powercontext/pull/2659) |
| Core 拒绝或供应方可能已收到请求 | 明确扣留。交付不明时保留“不确定”，停止自动重发 | 真正不可达时默认暂停，仅显式获准的部署可标记透传。能证明尚未发出时，执行器才可重新申请准入。[PR #2307（MERGED） · 拒绝与断线](https://github.com/oceanbase/powercontext/pull/2307#discussion_r4438631923) [主干的降级与重试条件](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/gateway/README.md) |

错误分类本身就是用户界面。DSH 曾把 `412` 前置条件失败显示为“服务不可用”，导致本该刷新修订的用户无法恢复。实际修复既改状态映射，也检查公开错误码是否传到调用方。[Issue #1872（CLOSED） · 返回码与调用表现](https://github.com/oceanbase/powercontext/issues/1872#issuecomment-6049050370) [PR #1883（MERGED） · 修正映射](https://github.com/oceanbase/powercontext/pull/1883#issuecomment-6052403240)

## 三、优先兑现历史引用和可恢复的写入，接口形式可以收敛

如果两个公开字段都回答同一问题，保留它们意味着长期定义优先级。准备回执的争议在发版前明确选了单一入口，同时修改真实消费端。另一边，Atomic Memory 替换旧集合的改动虽大，却逐条迁移能精确解释的历史引用。迁移会改变正在执行的任务输入时先停下。能证明新记录与旧记录指向同一事实，是兼容的前提。[Issue #2218（CLOSED） · 接口争议结案](https://github.com/oceanbase/powercontext/issues/2218#issuecomment-6571899594) [PR #2258（MERGED）](https://github.com/oceanbase/powercontext/pull/2258) [PR #1857（MERGED）](https://github.com/oceanbase/powercontext/pull/1857)

写入重试也依此判断。审批已提交、所有者写入未完成，而迁移先补上同一所有者时，重试曾因幂等键不同收到 409。修复先读回所有者，确与已证明的身份相同时返回成功，遇到不同所有者仍报冲突。相反，开发期可变的 `000` 草稿没有版本间升级承诺，团队明确允许重建。[PR #2787（MERGED）](https://github.com/oceanbase/powercontext/pull/2787) [PR #2713（MERGED）](https://github.com/oceanbase/powercontext/pull/2713)

## 四、保留当时引用的版本，允许重建用于阅读的结果

Source 的原始材料、生成时使用的声明版本、Artifact 的修订共同回答“当时根据什么得出这个结果”。搜索排序、当前可见状态和解释属于后续读取。新 Definition 注册后，如果重建器只能找回最新版本，当初的记忆仍在，出处却被替换了。评审为这种重建问题多次要求修改。声明无法确认时可退至中性，权威材料损坏则必须暴露错误。[PR #2004（MERGED） · 要求修改证据读回](https://github.com/oceanbase/powercontext/pull/2004#pullrequestreview-5529114827 "hidb4ai · Both reproduce through public SQLite flows and break evidence inspection and projection rebuild after successful Memory generation.") [PR #2004（MERGED） · 历史证据重建](https://github.com/oceanbase/powercontext/pull/2004#pullrequestreview-5580958792) [PR #2004（MERGED）](https://github.com/oceanbase/powercontext/pull/2004)

保留证据也要限定保存内容。PreparedContext 回执保留精确引用与预算事实，Gateway 的运行记录保留调用关联和用量，均无须复制用户正文。Handoff 交给新窗口的是选定的准备值或修订，接收方再确认自己能看到的现场。这三种记录分别回答“准备了什么”“执行器观察到什么”“接收方接受了什么”，不能彼此充作证明。[PR #2258（MERGED）](https://github.com/oceanbase/powercontext/pull/2258) [PR #2506（MERGED）](https://github.com/oceanbase/powercontext/pull/2506) [PR #1783（MERGED） · 接收与恢复](https://github.com/oceanbase/powercontext/pull/1783#discussion_r4237471930)

用于运维的 Server 诊断库是一个重要例外。为了查出哪段候选文字被省略，Dashboard 单独持久保存同次执行的原查询和候选、最终正文，包含文本中已有的敏感内容。读取要重新核对权限，普通日志和公开回执继续不带正文。采集与保留控制到快照仍是开放事项。[PR #2664（MERGED）](https://github.com/oceanbase/powercontext/pull/2664) [Issue #2689（OPEN）](https://github.com/oceanbase/powercontext/issues/2689) [主干的诊断存储与授权](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/rfcs/1435_explainable_prepared_context_receipts.md)

## 五、按可独立验证的行为拆单，必要时放弃已经写好的实现

Work Ledger 汇集了发布事务、租约、角色、部署和操作查询。关闭前，hidb4ai 报告取消已返回但记忆与游标已经落库。AlexStocks 又指出默认单节点仍走旧执行路径。让统一查询接口先上线，既解释不了默认用户能查到什么，也没解决底层发布与取消的一致性。他在关闭建议中写道，“继续在这个 diff 上收敛的成本已经高于重开。”建议先抽出不依赖分布式账本的准备与发布改动，再按依赖拆成六份。原 PR 关闭未合入，拆法是建议，各份的实施状态须另查。[PR #2270（CLOSED，未合入） · 取消与持久化不一致](https://github.com/oceanbase/powercontext/pull/2270#issuecomment-6519078534) [PR #2270（CLOSED，未合入） · 六份拆分建议](https://github.com/oceanbase/powercontext/pull/2270#issuecomment-6848331508 "AlexStocks · 继续在这个 diff 上收敛的成本已经高于重开。") [PR #2270（CLOSED，未合入） · 关闭原方案](https://github.com/oceanbase/powercontext/pull/2270#issuecomment-6848428380)

取舍也会随可用路径改变。未修改的 Codex 已经能通过非强制模式工作后，维护者关闭了为强制模式补齐加密项回执的实现，即使作者已经提供真实 API 验证。相反，同一会话内“每个工具步骤都重新召回”的问题已能独立复现，frf12 收回了将它与采集时机一起交付的早期意见。前者延期完整场景，后者缩小当前修复，判断依据都是用户现在能走通哪条路径。[PR #2429（CLOSED，未合入） · 关闭未合入的决定](https://github.com/oceanbase/powercontext/pull/2429#issuecomment-6910396020 "frf12 · we will defer support for running it with enforcing inference protection and close this PR without merging.") [Issue #2406（CLOSED） · 更正范围与身份条件](https://github.com/oceanbase/powercontext/issues/2406#issuecomment-6582117923)

## 六、统一可互操作的语义，宿主只承诺自己能证明的能力

能力矩阵评审中，PsiACE 要求尽可能从真实注册入口取得能力，无法直接提取时才维护显式清单并对照代码。一个早期方案从全局操作表给四个宿主都生成了同样的 14 个操作，被指出生成时没按目标能力过滤，后来关闭未合入。另一项已合入的重构只提取 Claude Code 和 Codex 实际共享的提示处理流程，宿主仍分别解释事件、携带自己的提示标识和超时预算。两案相照，可以看出共享达到哪一层就该停。[PR #1416（MERGED） · 清单维护方式](https://github.com/oceanbase/powercontext/pull/1416#pullrequestreview-5087811384 "PsiACE · Prefer collecting capabilities from actual registration surfaces where practical") [PR #1691（CLOSED，未合入） · 四个宿主工具同形](https://github.com/oceanbase/powercontext/pull/1691#discussion_r4089208697 "Alanxtl · 生成工具时忽略了 target 能力") [PR #1691（CLOSED，未合入） · 作者关闭并改议后续](https://github.com/oceanbase/powercontext/pull/1691#issuecomment-5988449971) [PR #2682（MERGED） · 宿主差异复核](https://github.com/oceanbase/powercontext/pull/2682#pullrequestreview-5955224908)

跨宿主 Handoff 验收允许先证明一对宿主。Gateway 的会话身份也先支持已核实的原生标识，其余宿主另查身份契约。frf12 的结案原话是“需要逐个确认身份契约后再加入协议范围明确的 adapter 或宿主插件”。共享协议要求的是同一 Scope、同一对象和可验证的结果。不同宿主能否捕捉一次换窗、一次分叉或一次写入，要凭宿主自己的证据。[Issue #1358（CLOSED）](https://github.com/oceanbase/powercontext/issues/1358) [Issue #2406（CLOSED） · 首批适配与后续范围](https://github.com/oceanbase/powercontext/issues/2406#issuecomment-6587893928 "frf12 · 需要逐个确认身份契约后再加入协议范围明确的 adapter 或宿主插件")
