# 决策偏好与方案选择倾向

首次开库与已有库的风险不同。用户已有数据时，启动后仍应看到原库。[首装默认值与已有库准入](003-storage-and-migrations.md) [Issue #992（CLOSED） · 首次与已有安装][is-992-c4762461256] [PR #2286（MERGED） · 快照准入与平台边界][pr-2286-r5692193445]

## 一、把有约束力的决定交给掌握事实的一方

Core 对最终载荷、授权与目标作决定，Gateway 在实际发送和释放时执行。路由上的遗留领域规则须按本次改动核实，见[系统职责](../domain/system-boundaries.md#对照开放的架构议题)。 [PR #2630（MERGED）][pr-2630] [Issue #2085（OPEN） · 分项进度][is-2085-c6678661105] [主干对领域规则归属的规定][src-agents]

Server 检查审批凭据，宿主才看得见窗口和交付。先找能观察该事实的一方，再决定约束落在哪里。 [Issue #1391（CLOSED） · 维护者结案][is-1391-c6571888626] [PR #2041（MERGED）][pr-2041] [PR #1783（MERGED） · 接收与恢复][pr-1783-d4237471930]

[候选、逐项外发、开 PR 与结案](001-review-authority.md#谁批准什么)分别核权。[设备采集](009-source-collection.md)另核注册主体。 [PR #2921（MERGED） · 提案与外发][pr-2921-r6143754185]

## 二、看降级会失去哪项保证，再决定能否继续

| 出错的位置 | 历史选择 | 放行的边界 |
| --- | --- | --- |
| 早期初装缺数据库依赖 | 未选库时可选 SQLite | 环境文件也算显式选择。12-05 的首装条件见[存储决策](003-storage-and-migrations.md#备选与决定)。 [PR #993（MERGED） · 配置与健康接口修订][pr-993-c4774833822] [Issue #992（CLOSED） · 首次与已有安装][is-992-c4762461256] |
| 生成解释回执失败 | 可省略回执，返回原本可以交付的上下文 | 诊断是可选项。原始准备错误与取消仍传播，调用方也不能据回执缺席断言没有检索回退。[Issue #2235（CLOSED） · 回执方案定案][is-2235-c6399038216] |
| 一个插件提供不了某段上下文 | 可交付其他片段，并留下该段缺席的原因 | 用户直接请求查看或搜索该插件内容时，返回不可用。调用对象变了，成功的含义也变了。[PR #2659（MERGED）][pr-2659] |
| Core 拒绝或供应方可能已收到请求 | 明确扣留。交付不明时保留“不确定”，停止自动重发 | 真正不可达时默认暂停，仅显式获准的部署可标记透传。能证明尚未发出时，执行器才可重新申请准入。[PR #2307（MERGED） · 拒绝与断线][pr-2307-d4438631923] [主干的降级与重试条件][src-gateway-readme] |

协议转换仍要保留 max_tokens 截断。[缓存前缀失效](010-cached-prefix-extraction.md)时可按原 Source 抽取。 [PR #2562（MERGED） · 截断原因][pr-2562-d4523270598]

DSH 曾把 412 显示成掉线。验收看用户能否按错误码恢复，见[契约映射](../rules/coding-and-contracts.md#把调用方做决定所需的信息传到最后一层)。 [Issue #1872（CLOSED） · 返回码与调用表现][is-1872-c6049050370] [PR #1883（MERGED） · 修正映射][pr-1883-c6052403240]

## 三、优先兑现历史引用和可恢复的写入，接口形式可以收敛

如果两个公开字段都回答同一问题，保留它们意味着长期定义优先级。准备回执的争议在发版前明确选了单一入口，同时修改真实消费端。另一边，Atomic Memory 替换旧集合的改动虽大，却逐条迁移能精确解释的历史引用。迁移会改变正在执行的任务输入时先停下。能证明新记录与旧记录指向同一事实，是兼容的前提。[Issue #2218（CLOSED） · 接口争议结案][is-2218-c6571899594] [PR #2258（MERGED）][pr-2258] [PR #1857（MERGED）][pr-1857]

写入重试也依此判断。审批已提交、所有者写入未完成，而迁移先补上同一所有者时，重试曾因幂等键不同收到 409。修复先读回所有者，确与已证明的身份相同时返回成功，遇到不同所有者仍报冲突。相反，开发期可变的 `000` 草稿没有版本间升级承诺，团队明确允许重建。[PR #2787（MERGED）][pr-2787] [PR #2713（MERGED）][pr-2713]

调低新写入的标签上限后，原有超限数据仍应能导出。已有幂等回执也要重验当前权限，后者见开放 PR 对提交 `7aa1ebb2` 的评审。[PR #2583（OPEN） · 受审提交][pr-2583-r5861972037] [PR #2816（MERGED） · 旧数据导出][pr-2816-r6053784175] [PR #2583（OPEN） · 命中回执后重验权限][pr-2583-d4540447735]

## 四、保留当时引用的版本，允许重建用于阅读的结果

Source、Definition 与 Artifact 须保留当时修订。能否用旧材料重建、何时退至中性，见[投影判据](004-memory-and-evidence.md#投影缺什么可以继续)。 [PR #2004（MERGED） · 要求修改证据读回][pr-2004-r5529114827] [PR #2004（MERGED） · 历史证据重建][pr-2004-r5580958792] [PR #2004（MERGED）][pr-2004]

准备回执记录选择，Gateway 记录执行，Handoff 由接收方确认。三者各能证明哪一步，见[术语对照](../domain/glossary-and-concepts.md#准备准入释放交接各自证明哪一步)。 [PR #2258（MERGED）][pr-2258] [PR #2506（MERGED）][pr-2506] [PR #1783（MERGED） · 接收与恢复][pr-1783-d4237471930]

例外是受权运维核查需要逐段正文。采集、保留与读取条件见[诊断存储](005-preparation-receipts.md#同一次执行如何供运维查看)。 [PR #2664（MERGED）][pr-2664] [Issue #2689（OPEN）][is-2689] [主干的诊断存储与授权][src-1435-explainable-prepared-context-receipts]

复用前缀可以节省输入成本，记忆仍须能在本轮 Source 中找到依据。评测里的候选即使被拒，模型已返回的 token 仍计入已知用量。[前缀成本对照](010-cached-prefix-extraction.md#何时值得复用) [PR #2435（MERGED） · 证据归属][pr-2435-d4455178440] [PR #2122（MERGED） · 失败回合用量][pr-2122-d4358140119]

## 五、按可独立验证的行为拆单，必要时放弃已经写好的实现

Work Ledger 没覆盖默认单节点的发布路径，取消后产物与游标仍可能提交。 [PR #2270（CLOSED，未合入） · 取消与持久化不一致][pr-2270-c6519078534] [PR #2270（CLOSED，未合入） · 默认路径与拆分建议][pr-2270-c6848331508]

原单关闭，六份拆分仅是建议。[重开判据与证据](../review/blocking-vs-nonblocking.md#何时关闭重开) [PR #2270（CLOSED，未合入） · 六份拆分建议][pr-2270-c6848331508] [PR #2270（CLOSED，未合入） · 关闭原方案][pr-2270-c6848428380]

非强制模式已可用，强制模式虽有真实 API 试验仍被延期。工具循环重复召回则能单独复现，维护者将采集时机留到后续。按默认用户能独立得到的结果确定范围。 [PR #2429（CLOSED，未合入） · 关闭未合入的决定][pr-2429-c6910396020] [Issue #2406（CLOSED） · 更正范围与身份条件][is-2406-c6582117923]

## 六、统一可互操作的语义，宿主只承诺自己能证明的能力

先从当前宿主的注册入口取能力。旧方案给四个端各列 14 项，未经过滤。共享提示处理只提取已一致的语义，事件身份、格式与超时由宿主提供。[跨端实践](../practices/cross-surface-coordination.md#共用流程保留宿主能观察到的差异) [PR #1416（MERGED） · 清单维护方式][pr-1416-r5087811384] [PR #1691（CLOSED，未合入） · 四个宿主工具同形][pr-1691-d4089208697] [PR #1691（CLOSED，未合入） · 作者关闭并改议后续][pr-1691-c5988449971] [PR #2682（MERGED） · 宿主差异复核][pr-2682-r5955224908]

Handoff 先验一对宿主即可。Gateway 只接入有稳定原生会话标识的宿主，其余各自证明身份契约。 [Issue #1358（CLOSED）][is-1358] [Issue #2406（CLOSED） · 首批适配与后续范围][is-2406-c6587893928]

[桌面安装预览](007-desktop-ops.md#固定版本的界面接通了哪些操作)和订阅通道都要标明实际验到的入口及账号。 [PR #2730（MERGED） · 原生行为][pr-2730-d4649109173] [PR #2563（MERGED） · 实际账号范围][pr-2563-c6761288317]

## 七、限量前先确定承诺保留的集合

第 101 条达标记忆可能是唯一需要修订的旧事实。默认写入对账若只取前 100 条，可能新增重复事实。若前 100 条均无权修改，还会漏掉唯一有权处理的一项。逐通道裁剪也可能改变融合后的第一名。[PR #2449（MERGED） · 第 101 条][pr-2449-d4455158630] [PR #2449（MERGED） · 授权后的候选][pr-2449-d4455158653] [PR #2449（MERGED） · 融合排序][pr-2449-d4455158639]

| 调用场景 | 可以限什么 | 核对结果 |
| --- | --- | --- |
| 展示 Top-K | 契约指定的返回条数 | 权限过滤、融合排序及并列顺序正确，最终前 K 条身份相同。 |
| 默认逐候选对账 | 每页加载的正文数 | 一次固定达标排名，分批比较全部可处理项。提交时复验读依赖，避免用并发修改前的版本发布。 |
| 显式选择 `one_pass` | 每个查询展示的相关记忆数 | 复用会话时预算计入前序回复，分支重新比较前重验授权。 |

默认处理调用不传 `limit`。SQLite 先固定轻量排名，再分页取正文，否则其他 Scope 的写入也可能使下一页漏项。`one_pass` 在调用处显式传入上限。评审在 `5ac36aec` 回读到第 101 条已纳入比较。[默认对账调用][src-atomic-memory-processing-l643] [显式限量调用][src-atomic-memory-processing-l746] [轻量排名与分页][src-atomic-memory-index-l344] [PR #2449（MERGED） · 修订后复核][pr-2449-d4563564220] [PR #2729（MERGED） · 预算与授权][pr-2729-c7029373142]

知识库分页的受审分支中，两集合各含 a.md，另有 b.md。不分页得三篇，每页一篇却只得两篇。应按完整排序身份续页。该提案在 12-02 仍开放，12-04 已关闭未合入。 [PR #2943（CLOSED，未合入） · 12-05 增量][v3-pr-2943] [PR #2943（OPEN） · 12-02 受审，当轮审查][pr-2943-r6143773384] [PR #2943（OPEN） · 12-02 受审，同名文档续页反例][pr-2943-d4763907729]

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
[v3-pr-2943]: https://github.com/oceanbase/powercontext/pull/2943
