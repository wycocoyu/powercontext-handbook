# 决策偏好与方案选择倾向

PowerContext 曾在首次启动时为用户选择 SQLite，也曾在已有 SQLite 库无法确认兼容时拒绝启动。首次运行时，用户还没有选库。库里一旦有了数据，启动成功就必须意味着用户仍能访问原来的数据。下面七项取舍都按同一尺度来读，先确定调用者已经获得什么承诺，再看这次改动会不会改变它。[Issue #992（CLOSED） · 首次与已有安装][is-992-c4762461256] [PR #2286（MERGED） · 快照准入与平台边界][pr-2286-r5692193445]

## 一、把有约束力的决定交给掌握事实的一方

在模型调用中，Core 拥有授权、策略和准入所需的状态，Gateway 接触真正的上游连接。把规则写在 Gateway 很方便，却可能出现 Core 检查 A、传输实际发往 B 的情况。团队让 Core 对最终载荷和目标作决定，Gateway 在实际发送和放行响应时执行。领域规则属于 Runtime 或相应 Artifact 服务。“传输层仍承担领域规则”的历史汇总单至快照仍开放，其中的架构建议要与已修复的具体错误分别判断。[PR #2630（MERGED）][pr-2630] [Issue #2085（OPEN） · 分项进度][is-2085-c6678661105] [主干对领域规则归属的规定][src-agents]

这项偏好有明确限度。Server 能决定谁有权批准候选，却不能从一个 API 调用推断屏幕前有人。团队保留持有 `scope.review` 的自动调用者，给 MCP 增加供宿主显示的注解，由需要人工独立审批的部署隔离凭据。相反，只有宿主知道窗口是否真的打开，Handoff 的接受也只能由接收方在现场核验。新增一种约束时，应先指出谁能观察并强制它。[Issue #1391（CLOSED） · 维护者结案][is-1391-c6571888626] [PR #2041（MERGED）][pr-2041] [PR #1783（MERGED） · 接收与恢复][pr-1783-d4237471930]

社区外发要再问一次批准的对象。pc-mate 的提案给维护者审阅，一次批准只覆盖指定目标、正文和 case 版本。[谁批准什么](001-review-authority.md#谁批准什么) [PR #2921（MERGED） · 提案与外发][pr-2921-r6143754185] 设备采集则要核对 runner 的注册主体。[Source 目标委派](009-source-collection.md)

## 二、看降级会失去哪项保证，再决定能否继续

| 出错的位置 | 历史选择 | 放行的边界 |
| --- | --- | --- |
| 初装时缺嵌入式数据库依赖 | 可以为尚未选库的用户选择 SQLite，公开实际后端和相关限制 | 环境文件也算显式选择。已有库不可用时，静默换成空库会让数据看起来消失。[PR #993（MERGED） · 配置与健康接口修订][pr-993-c4774833822] [Issue #992（CLOSED） · 首次与已有安装][is-992-c4762461256] |
| 生成解释回执失败 | 可省略回执，返回原本可以交付的上下文 | 诊断是可选项。原始准备错误与取消仍传播，调用方也不能据回执缺席断言没有检索回退。[Issue #2235（CLOSED） · 回执方案定案][is-2235-c6399038216] |
| 一个插件提供不了某段上下文 | 可交付其他片段，并留下该段缺席的原因 | 用户直接请求查看或搜索该插件内容时，返回不可用。调用对象变了，成功的含义也变了。[PR #2659（MERGED）][pr-2659] |
| Core 拒绝或供应方可能已收到请求 | 明确扣留。交付不明时保留“不确定”，停止自动重发 | 真正不可达时默认暂停，仅显式获准的部署可标记透传。能证明尚未发出时，执行器才可重新申请准入。[PR #2307（MERGED） · 拒绝与断线][pr-2307-d4438631923] [主干的降级与重试条件][src-gateway-readme] |

OAuth 订阅返回能解析的 JSON，仍可能因为 `max_tokens` 提前结束。转换后的结果要保留截断状态，让调用方决定能否续写。缓存前缀不可用时则有完整 Source 可供普通抽取。[PR #2562（MERGED） · 截断原因][pr-2562-d4523270598] [缓存失效的处理](010-cached-prefix-extraction.md)

错误分类本身就是用户界面。DSH 曾把 `412` 前置条件失败显示为“服务不可用”，导致本该刷新修订的用户无法恢复。实际修复既改状态映射，也检查公开错误码是否传到调用方。[Issue #1872（CLOSED） · 返回码与调用表现][is-1872-c6049050370] [PR #1883（MERGED） · 修正映射][pr-1883-c6052403240]

## 三、优先兑现历史引用和可恢复的写入，接口形式可以收敛

如果两个公开字段都回答同一问题，保留它们意味着长期定义优先级。准备回执的争议在发版前明确选了单一入口，同时修改真实消费端。另一边，Atomic Memory 替换旧集合的改动虽大，却逐条迁移能精确解释的历史引用。迁移会改变正在执行的任务输入时先停下。能证明新记录与旧记录指向同一事实，是兼容的前提。[Issue #2218（CLOSED） · 接口争议结案][is-2218-c6571899594] [PR #2258（MERGED）][pr-2258] [PR #1857（MERGED）][pr-1857]

写入重试也依此判断。审批已提交、所有者写入未完成，而迁移先补上同一所有者时，重试曾因幂等键不同收到 409。修复先读回所有者，确与已证明的身份相同时返回成功，遇到不同所有者仍报冲突。相反，开发期可变的 `000` 草稿没有版本间升级承诺，团队明确允许重建。[PR #2787（MERGED）][pr-2787] [PR #2713（MERGED）][pr-2713]

调低新写入的标签上限后，原有超限数据仍应能导出。已有幂等回执也要重验当前权限，后者见开放 PR 对提交 `7aa1ebb2` 的评审。[PR #2583（OPEN） · 受审提交][pr-2583-r5861972037] [PR #2816（MERGED） · 旧数据导出][pr-2816-r6053784175] [PR #2583（OPEN） · 命中回执后重验权限][pr-2583-d4540447735]

## 四、保留当时引用的版本，允许重建用于阅读的结果

Source 的原始材料、生成时使用的声明版本、Artifact 的修订共同回答“当时根据什么得出这个结果”。搜索排序、当前可见状态和解释属于后续读取。新 Definition 注册后，如果重建器只能找回最新版本，当初的记忆仍在，出处却被替换了。评审为这种重建问题多次要求修改。声明无法确认时可退至中性，权威材料损坏则必须暴露错误。[PR #2004（MERGED） · 要求修改证据读回][pr-2004-r5529114827] [PR #2004（MERGED） · 历史证据重建][pr-2004-r5580958792] [PR #2004（MERGED）][pr-2004]

保留证据也要限定保存内容。PreparedContext 回执保留精确引用与预算事实，Gateway 的运行记录保留调用关联和用量，均无须复制用户正文。Handoff 交给新窗口的是选定的准备值或修订，接收方再确认自己能看到的现场。这三种记录分别回答“准备了什么”“执行器观察到什么”“接收方接受了什么”，不能彼此充作证明。[PR #2258（MERGED）][pr-2258] [PR #2506（MERGED）][pr-2506] [PR #1783（MERGED） · 接收与恢复][pr-1783-d4237471930]

用于运维的 Server 诊断库是一个重要例外。为了查出哪段候选文字被省略，Dashboard 单独持久保存同次执行的原查询和候选、最终正文，包含文本中已有的敏感内容。读取要重新核对权限，普通日志和公开回执继续不带正文。采集与保留控制到快照仍是开放事项。[PR #2664（MERGED）][pr-2664] [Issue #2689（OPEN）][is-2689] [主干的诊断存储与授权][src-1435-explainable-prepared-context-receipts]

复用前缀可以节省输入成本，记忆仍须能在本轮 Source 中找到依据。评测里的候选即使被拒，模型已返回的 token 仍计入已知用量。[前缀成本对照](010-cached-prefix-extraction.md#何时值得复用) [PR #2435（MERGED） · 证据归属][pr-2435-d4455178440] [PR #2122（MERGED） · 失败回合用量][pr-2122-d4358140119]

## 五、按可独立验证的行为拆单，必要时放弃已经写好的实现

**默认单节点用户能独立得到什么？** Work Ledger 将发布、租约、角色和查询放在一起，默认单节点却仍走旧执行路径。先交付查询也无法保证取消已经返回时，记忆与游标尚未落库。[PR #2270（CLOSED，未合入） · 取消与持久化不一致][pr-2270-c6519078534] [PR #2270（CLOSED，未合入） · 默认路径与拆分建议][pr-2270-c6848331508]

AlexStocks 在关闭建议中写道，“继续在这个 diff 上收敛的成本已经高于重开。”他建议先抽出不依赖分布式账本的准备与发布，再按依赖拆成六份。原 PR 关闭未合入，各份的实施状态须另查。[PR #2270（CLOSED，未合入） · 六份拆分建议][pr-2270-c6848331508] [PR #2270（CLOSED，未合入） · 关闭原方案][pr-2270-c6848428380]

取舍也会随可用路径改变。未修改的 Codex 已经能通过非强制模式工作后，维护者关闭了为强制模式补齐加密项回执的实现，即使作者已经提供真实 API 验证。相反，同一会话内“每个工具步骤都重新召回”的问题已能独立复现，frf12 收回了将它与采集时机一起交付的早期意见。前者延期完整场景，后者缩小当前修复，判断依据都是用户现在能走通哪条路径。[PR #2429（CLOSED，未合入） · 关闭未合入的决定][pr-2429-c6910396020] [Issue #2406（CLOSED） · 更正范围与身份条件][is-2406-c6582117923]

## 六、统一可互操作的语义，宿主只承诺自己能证明的能力

能力矩阵评审中，PsiACE 要求尽可能从真实注册入口取得能力，无法直接提取时才维护显式清单并对照代码。一个早期方案从全局操作表给四个宿主都生成了同样的 14 个操作，被指出生成时没按目标能力过滤，后来关闭未合入。另一项已合入的重构只提取 Claude Code 和 Codex 实际共享的提示处理流程，宿主仍分别解释事件、携带自己的提示标识和超时预算。两案相照，可以看出共享达到哪一层就该停。[PR #1416（MERGED） · 清单维护方式][pr-1416-r5087811384] [PR #1691（CLOSED，未合入） · 四个宿主工具同形][pr-1691-d4089208697] [PR #1691（CLOSED，未合入） · 作者关闭并改议后续][pr-1691-c5988449971] [PR #2682（MERGED） · 宿主差异复核][pr-2682-r5955224908]

跨宿主 Handoff 验收允许先证明一对宿主。Gateway 的会话身份也先支持已核实的原生标识，其余宿主另查身份契约。frf12 的结案原话是“需要逐个确认身份契约后再加入协议范围明确的 adapter 或宿主插件”。共享协议要求的是同一 Scope、同一对象和可验证的结果。不同宿主能否捕捉一次换窗、一次分叉或一次写入，要凭宿主自己的证据。[Issue #1358（CLOSED）][is-1358] [Issue #2406（CLOSED） · 首批适配与后续范围][is-2406-c6587893928]

Desktop 预览可以模拟本机安装完成。产品模式的同一按钮会禁用，保存和激活已有连接则有真实入口。订阅协议也按具体账号和路由验收。[Desktop 界面入口](007-desktop-ops.md#固定版本的界面接通了哪些操作) [PR #2730（MERGED） · 原生行为][pr-2730-d4649109173] [PR #2563（MERGED） · 实际账号范围][pr-2563-c6761288317]

## 七、限量前先确定承诺保留的集合

第 101 条达标记忆可能是唯一需要修订的旧事实。默认写入对账若只取前 100 条，可能新增重复事实。若前 100 条均无权修改，还会漏掉唯一有权处理的一项。逐通道裁剪也可能改变融合后的第一名。[PR #2449（MERGED） · 第 101 条][pr-2449-d4455158630] [PR #2449（MERGED） · 授权后的候选][pr-2449-d4455158653] [PR #2449（MERGED） · 融合排序][pr-2449-d4455158639]

| 调用场景 | 可以限什么 | 核对结果 |
| --- | --- | --- |
| 展示 Top-K | 契约指定的返回条数 | 权限过滤、融合排序及并列顺序正确，最终前 K 条身份相同。 |
| 默认逐候选对账 | 每页加载的正文数 | 一次固定达标排名，分批比较全部可处理项。提交时复验读依赖，避免用并发修改前的版本发布。 |
| 显式选择 `one_pass` | 每个查询展示的相关记忆数 | 复用会话时预算计入前序回复，分支重新比较前重验授权。 |

默认处理调用不传 `limit`。SQLite 先固定轻量排名，再分页取正文，否则其他 Scope 的写入也可能使下一页漏项。`one_pass` 在调用处显式传入上限。评审在 `5ac36aec` 回读到第 101 条已纳入比较。[默认对账调用][src-atomic-memory-processing-l643] [显式限量调用][src-atomic-memory-processing-l746] [轻量排名与分页][src-atomic-memory-index-l344] [PR #2449（MERGED） · 修订后复核][pr-2449-d4563564220] [PR #2729（MERGED） · 预算与授权][pr-2729-c7029373142]

同样的问题会出现在目录续页。知识库开放提案的受审提交 `ba5e1606` 中，两个集合都有 `a.md`，第三篇是 `b.md`。不分页能列出三篇，每页取一篇却只读到两篇。只用路径续页会跳过同名项。验收应对照完整排序身份和顺序。[PR #2943（OPEN） · 当轮审查][pr-2943-r6143773384] [PR #2943（OPEN） · 同名文档续页反例][pr-2943-d4763907729]

[is-992-c4762461256]: https://github.com/oceanbase/powercontext/issues/992#issuecomment-4762461256 "wayyoungboy · fail clearly instead of silently switching to a fresh SQLite database."
[pr-2286-r5692193445]: https://github.com/oceanbase/powercontext/pull/2286#pullrequestreview-5692193445
[pr-2630]: https://github.com/oceanbase/powercontext/pull/2630
[is-2085-c6678661105]: https://github.com/oceanbase/powercontext/issues/2085#issuecomment-6678661105
[src-agents]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/AGENTS.md
[is-1391-c6571888626]: https://github.com/oceanbase/powercontext/issues/1391#issuecomment-6571888626 "PsiACE · align the approval documentation and MCP annotations with the implemented authorization contract."
[pr-2041]: https://github.com/oceanbase/powercontext/pull/2041
[pr-1783-d4237471930]: https://github.com/oceanbase/powercontext/pull/1783#discussion_r4237471930
[pr-2921-r6143754185]: https://github.com/oceanbase/powercontext/pull/2921#pullrequestreview-6143754185
[pr-993-c4774833822]: https://github.com/oceanbase/powercontext/pull/993#issuecomment-4774833822
[is-2235-c6399038216]: https://github.com/oceanbase/powercontext/issues/2235#issuecomment-6399038216 "AlexStocks · an absent Receipt does not imply that no fallback occurred."
[pr-2659]: https://github.com/oceanbase/powercontext/pull/2659
[pr-2307-d4438631923]: https://github.com/oceanbase/powercontext/pull/2307#discussion_r4438631923
[src-gateway-readme]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/gateway/README.md
[pr-2562-d4523270598]: https://github.com/oceanbase/powercontext/pull/2562#discussion_r4523270598
[is-1872-c6049050370]: https://github.com/oceanbase/powercontext/issues/1872#issuecomment-6049050370
[pr-1883-c6052403240]: https://github.com/oceanbase/powercontext/pull/1883#issuecomment-6052403240
[is-2218-c6571899594]: https://github.com/oceanbase/powercontext/issues/2218#issuecomment-6571899594
[pr-2258]: https://github.com/oceanbase/powercontext/pull/2258
[pr-1857]: https://github.com/oceanbase/powercontext/pull/1857
[pr-2787]: https://github.com/oceanbase/powercontext/pull/2787
[pr-2713]: https://github.com/oceanbase/powercontext/pull/2713
[pr-2583-r5861972037]: https://github.com/oceanbase/powercontext/pull/2583#pullrequestreview-5861972037
[pr-2816-r6053784175]: https://github.com/oceanbase/powercontext/pull/2816#pullrequestreview-6053784175
[pr-2583-d4540447735]: https://github.com/oceanbase/powercontext/pull/2583#discussion_r4540447735
[pr-2004-r5529114827]: https://github.com/oceanbase/powercontext/pull/2004#pullrequestreview-5529114827 "hidb4ai · Both reproduce through public SQLite flows and break evidence inspection and projection rebuild after successful Memory generation."
[pr-2004-r5580958792]: https://github.com/oceanbase/powercontext/pull/2004#pullrequestreview-5580958792
[pr-2004]: https://github.com/oceanbase/powercontext/pull/2004
[pr-2506]: https://github.com/oceanbase/powercontext/pull/2506
[pr-2664]: https://github.com/oceanbase/powercontext/pull/2664
[is-2689]: https://github.com/oceanbase/powercontext/issues/2689
[src-1435-explainable-prepared-context-receipts]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/rfcs/1435_explainable_prepared_context_receipts.md
[pr-2435-d4455178440]: https://github.com/oceanbase/powercontext/pull/2435#discussion_r4455178440
[pr-2122-d4358140119]: https://github.com/oceanbase/powercontext/pull/2122#discussion_r4358140119
[pr-2270-c6519078534]: https://github.com/oceanbase/powercontext/pull/2270#issuecomment-6519078534
[pr-2270-c6848331508]: https://github.com/oceanbase/powercontext/pull/2270#issuecomment-6848331508
[pr-2270-c6848428380]: https://github.com/oceanbase/powercontext/pull/2270#issuecomment-6848428380
[pr-2429-c6910396020]: https://github.com/oceanbase/powercontext/pull/2429#issuecomment-6910396020 "frf12 · we will defer support for running it with enforcing inference protection and close this PR without merging."
[is-2406-c6582117923]: https://github.com/oceanbase/powercontext/issues/2406#issuecomment-6582117923
[pr-1416-r5087811384]: https://github.com/oceanbase/powercontext/pull/1416#pullrequestreview-5087811384 "PsiACE · Prefer collecting capabilities from actual registration surfaces where practical"
[pr-1691-d4089208697]: https://github.com/oceanbase/powercontext/pull/1691#discussion_r4089208697 "Alanxtl · 生成工具时忽略了 target 能力"
[pr-1691-c5988449971]: https://github.com/oceanbase/powercontext/pull/1691#issuecomment-5988449971
[pr-2682-r5955224908]: https://github.com/oceanbase/powercontext/pull/2682#pullrequestreview-5955224908
[is-1358]: https://github.com/oceanbase/powercontext/issues/1358
[is-2406-c6587893928]: https://github.com/oceanbase/powercontext/issues/2406#issuecomment-6587893928 "frf12 · 需要逐个确认身份契约后再加入协议范围明确的 adapter 或宿主插件"
[pr-2730-d4649109173]: https://github.com/oceanbase/powercontext/pull/2730#discussion_r4649109173
[pr-2563-c6761288317]: https://github.com/oceanbase/powercontext/pull/2563#issuecomment-6761288317
[pr-2449-d4455158630]: https://github.com/oceanbase/powercontext/pull/2449#discussion_r4455158630
[pr-2449-d4455158653]: https://github.com/oceanbase/powercontext/pull/2449#discussion_r4455158653
[pr-2449-d4455158639]: https://github.com/oceanbase/powercontext/pull/2449#discussion_r4455158639
[src-atomic-memory-processing-l643]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/builtin/runtime/atomic_memory_processing.py#L643-L654
[src-atomic-memory-processing-l746]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/builtin/runtime/atomic_memory_processing.py#L746-L764
[src-atomic-memory-index-l344]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/builtin/persistence/sqlite/atomic_memory_index.py#L344-L367
[pr-2449-d4563564220]: https://github.com/oceanbase/powercontext/pull/2449#discussion_r4563564220
[pr-2729-c7029373142]: https://github.com/oceanbase/powercontext/pull/2729#issuecomment-7029373142
[pr-2943-r6143773384]: https://github.com/oceanbase/powercontext/pull/2943#pullrequestreview-6143773384
[pr-2943-d4763907729]: https://github.com/oceanbase/powercontext/pull/2943#discussion_r4763907729
