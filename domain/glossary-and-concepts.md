# 核心概念与状态不变量

## 一份材料从采集到引用，哪个值可以作证

| 概念 | 事实来自哪里 | 向后追溯时要保留什么 |
| --- | --- | --- |
| Source（来源证据） | 适配器解析输入或定位外部材料，采集后在相应 Scope 的 Source journal 有记录。采集可以先于任何模型处理。 | 保留 Source 引用、实际材料与绑定的 Definition 身份。同一身份下更改内容重新提交，会把两次观察混为一谈。[Source 工作流][src-sources] [PR #2004（MERGED）][pr-2004] |
| Artifact / Revision（制品及修订） | family 服务按规则写入可复用内容。相同制品身份可有多个不可变修订。head 是当前版本的入口。lineage 记录该修订使用的 Source 和其他制品引用。 | 引用 Scope 下的精确 family、制品 ID、revision。用最新 head 替换旧引用，会让历史结论依赖后来改写的内容。[Core 协议][src-core-protocol] |
| Candidate / Review（待审候选与审批） | 走候选流程时，提案带有自己的 `version`。修订待审提案使版本增加。对刚审过的版本显式批准，才会提交结果并留下审批决定。拒绝是终态，可另提新候选。 | 查看候选版本、决策与精确的结果引用。启用授权时还需 `scope.review`、证据与目标权限。获权的提案者可以批准自己的候选。若部署承诺独立人工审核，必须分开身份和凭据。宿主确认提示不能证明是谁批准。[PR #2041（MERGED）][pr-2041] [候选与权限][src-review-candidates] |
| 派生投影 | 检索、列表或当前状态的读取视图从权威记录产生。声明缺失或无法核实，可给出中性的 `untrusted` / `unknown`。可信度声明本身不赋予排序加分或写权限。 | 用原 Definition、已保留的材料和精确修订重建。原材料损坏或数据库读取失败应暴露错误，以今天的默认值重算旧摘要会使证据无法复核。[PR #2004（MERGED）][pr-2004] [PR #2004（MERGED）][pr-2004-d4279839051] |

同一句部署结论可以是一条已采集的 Source、某条 Atomic Memory 的正文，或某次召回的片段。分别查 Source 日志、精确制品修订和当次准备记录，得到的证据才对应所问的问题。是否经过 Candidate 取决于写入方式。Experience、Skill 的生成提案要经审核，支持显式创建的制品族也可直接写入正式修订。[上下文形成与使用][src-architecture]

## 两类 Memory 的同名操作

| 操作 | Topic Memory（长期主题） | Atomic Memory（独立的事实、偏好或决定） |
| --- | --- | --- |
| 写入 / flush | 从一个 Scope 的 Source 窗口形成主题，也可直接写入完整标题、摘要和详情。`flush` 持久受理后台请求。`accepted` 只说明已受理，`idle` 说明游标已追平。 | 可显式创建或修订一条记忆，也可从 Scope 的 Source 窗口抽取。兼容入口 `memory/flush` 实际运行 Atomic 处理，返回的 `memory` 为 null。写入闸门判 HOLD 时不发布记忆，但该窗口已消费，原因可查。 |
| search | 专用搜索只查此 Scope 的当前主题 head，返回标题、摘要、片段和精确引用。部署决定使用全文或混合模式。 | 普通搜索只选 `active` 记忆，结果含精确修订和状态版本。管理列表可包含 `forgotten`、`merged`、`retired`。 |
| get / 修改 | 把搜索给出的完整引用交给精确读取，得到命中时的详情。通用替换携带当前正文 ETag，创建下一修订。 | 精确修订读取历史正文。改变生命周期另有 `state_version`，遗忘不增加正文 revision。普通全量替换使用正文 ETag。合并或恢复需遵守相应状态约束。 |
| 迁移 / 恢复 | 对耗尽预算的处理前沿，保留 Source、游标和阻塞记录，由运维按精确对象重试。普通 flush 或重启不补充额度。已有库的恢复结构须显式迁移。 | 旧 Memory 集合需停服转换为独立 Atomic 身份，能还原到具体条目的引用转为精确修订，集合留作离线归档。旧 `entries/get` 的 target 能映到当前 Atomic 记录。旧 citation 不能当作新的精确历史引用重放。 |

Topic 的一个窗口若产生不合格的 proposal，整个窗口不发布，原 head、索引和游标保持。这与 Atomic 写入闸门的 HOLD 有不同的进度语义。两者都不能从“没有新内容”推断游标位置。Topic 的专用 MCP 工具提供 search/get，flush 由 HTTP 发起。[Topic 工作流][src-topic-memory] [Atomic 操作与旧路由][src-atomic-memory] [集合迁移][src-atomic-memory-migration] [PR #1809（MERGED）][pr-1809-d4209424617] [PR #1857（MERGED）][pr-1857]

## 准备、准入、释放、交接各自证明哪一步

| 事件与事实来源 | 可以确认 | 下一步仍需谁确认 |
| --- | --- | --- |
| PreparedContext Receipt，来自一次 Core 准备执行 | 调用方可用 `include_receipt` 请求解释本次检索选择、遗漏和最终组装的字节关联。公开回执不复制正文，构造失败或超过 8192 字节时可省略，准备结果仍返回。 | 宿主是否注入、模型是否看见或采用，要分别观察宿主与模型调用。回执不能代替模型请求的准入。[PR #2258（MERGED）][pr-2258-c6516345810] [Issue #2235（CLOSED）][is-2235-c6399038216] [同次执行的回执构建][src-receipt-builder-l277] |
| Gateway Admission，来自 Core 的 `before_send` | Core 对最终渲染的载荷作出有期限的裁决。特权发送使用 Core 返回的目标、协议与绑定。 | Gateway 执行裁决。`block` 或 `withhold` 时上游接收零字节。获准尝试后，由传输端报告确定未发、已交付或结果不明。获得许可本身不能证明上游已收到。[PR #2313（MERGED）][pr-2313] [PR #2516（MERGED）][pr-2516] [PR #2630（MERGED）][pr-2630] |
| Response Release，来自 Core 的 `before_release` 和 Gateway 的执行 | 对应本次实际发送的响应可否交给客户端。流式内容同样要检查后才交付。拒绝释放时扣留内容并取消上游。 | 上游处理可能已经发生。传输结果不明时保留该状态，不能因没有交付给客户端就自动重发。[PR #2307（MERGED）][pr-2307-r5710255070] [发送与释放实现][src-executor] |
| Handoff Rollover，来自发送方宿主 | 宿主选择换窗，按需准备临时 Handoff 或提交持久修订，再把精确对象交给绑定在原 Scope 的新会话。`rollover_reasons` 只记录准备动机。 | 新会话重新核对对象、证据、当前工作状态、能力与授权。交付成功还要等接收回执才能声明接受。[PR #1783（MERGED）][pr-1783-d4228042792] [PR #1783（MERGED）][pr-1783-d4237471119] |
| Handoff Acceptance，来自接收方持久确认 | 接收方核对指定准备值或已提交修订后记录确认。后续使用 `handoff_receipt_ref` 要求对应已提交修订的精确 accepted 回执。 | 接收不授予执行权限。未确认前保留原会话。已提交的版本可重送，仅有准备值且载体丢失时回到原会话重新准备。[PR #1783（MERGED）][pr-1783-d4237471930] [交接与回执接口][src-interfaces] |

## Scope、Target、Capability Matrix 各回答什么

**Scope 回答项目上下文属于哪里。** `scope_id` 是 Server 的不透明标识。宿主把工作区持久绑定到已经存在的 Scope，未绑定时可能选择默认 Scope。目录名、父子关系和调用者持有的 Scope ID 都不能建立身份或赋予权限。[Scope 与访问控制][src-scopes-and-access] [PR #2043（MERGED）][pr-2043-d4306010304]

**Target 要连同动作一起读。** 在宿主适配讨论中，它指被安装、生成或验证的宿主目标，目标自己的工具集合决定能兑现的能力。Skill 发布时，target 是在实际 Server 主机注册的安装位置。在 Source 采集里，target 是分配给特定 runner 的采集任务。在 Gateway 中，是 Core 准入给出的上游目的地。没有一个通用的 target 可以替代 Scope 权限、接收者身份或这次发送的授权。[PR #1691（CLOSED，未合入）][pr-1691-d4089208697] [Skill 安装目标][src-configure-agent-skill-targets] [Source 采集目标][src-source-plugins] [PR #2630（MERGED）][pr-2630]

**能力矩阵回答某个集成在什么版本、以什么证据支持哪种操作。** 读一行要同时看 `availability`、能力、工具集、实现和测试。词表中的 `released` 表示带标签的版本可取得，`master_only` 表示已在主干实现，`experimental` 表示评估用途、稳定性未承诺。`proposed` 仍是计划，`unsupported` 有明确不支持的理由。固定快照里 Codex 项为 `master_only`，其压缩前生命周期又单列为不支持。目录排除项另有含义，例如 Cindy 有受限评估，lifecycle 是共享辅助代码。两者都不能靠目录存在晋升为合格宿主。[集成能力与排除理由][src-capabilities]

[src-sources]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/workflows/sources.md
[pr-2004]: https://github.com/oceanbase/powercontext/pull/2004
[src-core-protocol]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/development/core-protocol.md
[pr-2041]: https://github.com/oceanbase/powercontext/pull/2041
[src-review-candidates]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/workflows/review-candidates.md
[pr-2004-d4279839051]: https://github.com/oceanbase/powercontext/pull/2004#discussion_r4279839051
[src-architecture]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/workflows/architecture.md
[src-topic-memory]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/workflows/topic-memory.md
[src-atomic-memory]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/workflows/atomic-memory.md
[src-atomic-memory-migration]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/operate/atomic-memory-migration.md
[pr-1809-d4209424617]: https://github.com/oceanbase/powercontext/pull/1809#discussion_r4209424617
[pr-1857]: https://github.com/oceanbase/powercontext/pull/1857
[pr-2258-c6516345810]: https://github.com/oceanbase/powercontext/pull/2258#issuecomment-6516345810
[is-2235-c6399038216]: https://github.com/oceanbase/powercontext/issues/2235#issuecomment-6399038216
[src-receipt-builder-l277]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/builtin/runtime/receipt_builder.py#L277-L368
[pr-2313]: https://github.com/oceanbase/powercontext/pull/2313
[pr-2516]: https://github.com/oceanbase/powercontext/pull/2516
[pr-2630]: https://github.com/oceanbase/powercontext/pull/2630
[pr-2307-r5710255070]: https://github.com/oceanbase/powercontext/pull/2307#pullrequestreview-5710255070
[src-executor]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/gateway/crates/pc-gateway-core/src/executor.rs
[pr-1783-d4228042792]: https://github.com/oceanbase/powercontext/pull/1783#discussion_r4228042792
[pr-1783-d4237471119]: https://github.com/oceanbase/powercontext/pull/1783#discussion_r4237471119
[pr-1783-d4237471930]: https://github.com/oceanbase/powercontext/pull/1783#discussion_r4237471930
[src-interfaces]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/develop/interfaces.md
[src-scopes-and-access]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/workflows/scopes-and-access.md
[pr-2043-d4306010304]: https://github.com/oceanbase/powercontext/pull/2043#discussion_r4306010304
[pr-1691-d4089208697]: https://github.com/oceanbase/powercontext/pull/1691#discussion_r4089208697
[src-configure-agent-skill-targets]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/workflows/configure-agent-skill-targets.md
[src-source-plugins]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/workflows/source-plugins.md
[src-capabilities]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/integrations/capabilities.toml
