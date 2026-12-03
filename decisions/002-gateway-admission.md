# 002　Gateway 在发送和释放前分别向 Core 取准入决定

## 决策背景

模型请求离开本机之后，供应方可能已经开始生成或计费。收到响应后，Gateway 又面临另一个决定，即内容能否交给客户端。单次请求开头的授权，无法覆盖第二个时点的内容、授权状态或目标变化。设计将模型流量交给独立 Rust 执行器，Core 保留隐私、容量及准入策略。包含多项 Core 改动的大 PR 关闭后，精确复用与最终载荷准入另行合入，给执行器提供可检查的接口。[PR #2199（MERGED）][pr-2199] [PR #2264（CLOSED，未合入）][pr-2264] [PR #2313（MERGED）][pr-2313]

## 评审怎样排除备选方案

- **把检查错误一律当成 Core 离线。** AlexStocks 在一个待审版本记录了“gate 返回非 2xx 被判成 `GateUnavailable` → 走 `PassthroughWithoutMemory`，绕过全部检查”。这里 Core 已经作答。把明确拒绝归类成不可达，会让降级配置改变授权决定。[PR #2307（MERGED） · 四项复核][pr-2307-c6568722349]
- **分别配置检查的目标和实际发送的地址。** 审过目标 A 的请求仍可能发往另一个地址。后续实现从 Core 对最终载荷的特权准入结果取得目标和协议，并核对模型，使策略判断和真实发送指向同一处。[PR #2630（MERGED）][pr-2630]
- **交付不明就重新发送。** 超时或收到部分响应时，调用方缺的是结果，供应方可能已执行。只允许执行器在能证明上次尚未发出时，在原截止时间内再次申请准入并重试。[PR #2307（MERGED） · 执行器实测][pr-2307-r5710255070] [主干的重试与取消说明][src-gateway-readme]

## 拍板与依据

先检查最终请求，获准后才发送。收到响应先缓冲，再用与本次发送绑定的身份检查能否释放。流式接口也要在批准后回放，拒绝释放时取消上游并扣留内容。外部只看 HTTP 成功、凭据可用或本地缓存命中，都不足以代替 Core 的决定。设计落地后，Gateway 又补上对非强制模式的支持。可信 Core 明示非强制时可接受未完全覆盖的隐私检查，仍检查阶段、绑定、有效期和拒绝结果。[PR #2307（MERGED）][pr-2307] [PR #2457（MERGED）][pr-2457] [主干的请求与响应路径][src-gateway-readme]

## 两处有意保留的边界

Core 确实不可达时，默认暂停流量。部署显式配置 `PC_GATEWAY_DEGRADE=passthrough`，且 Core 的保护设置允许时，才可作带标记的透传。鉴权失败、明确拒绝和畸形的检查响应没有这个待遇。工具循环则可以复用已经准备的原字节和位置，每次实际发送、释放仍要检查。frf12 当时要求宿主提供稳定的会话标识。关于后来增加的进程内重放键及其隔离限制，见[跨端协同](../practices/cross-surface-coordination.md#哪些对齐应当另开一单)。[PR #2307（MERGED） · 拒绝与断线][pr-2307-d4438631923] [Issue #2406（CLOSED） · 更正范围与身份条件][is-2406-c6582117923] [主干的断线规则][src-gateway-readme]

后台若要借同一模型前缀抽取记忆，另需核对本轮 Source 和缓存成本。[缓存前缀抽取](010-cached-prefix-extraction.md)

未修改的 Codex 是另一个反例。frf12 起先同意在目标上补输出上限、为可核实来源的加密项设计显式许可。后来非强制路径已经可用，维护者决定延期强制保护模式下的支持。Issue 按不再计划关闭，配套 PR 关闭未合入。鉴权和 Scope 授权仍独立生效。这条讨论留下了取舍理由，也限定了哪些能力可以写入使用说明。[Issue #2420（CLOSED） · 最初接受的设计][is-2420-c6589983206] [PR #2429（CLOSED，未合入） · 关闭未合入的决定][pr-2429-c6910396020] [Issue #2420（CLOSED） · 延期结案][is-2420-c6910399314]

## 换协议后谁决定已经完成

订阅账号决定能访问哪些上游模型与协议。固定版 Codex 订阅由 CLI 续期，只走 Responses。Gemini 接受 Chat 并转成非流式 Code Assist。Claude CLI 通道只承诺有条件的单轮文本。Core 在发送前检查最终请求，在释放前检查客户端将收到的内容。[各通道的路由、凭据与续期责任][src-subscriptions-l3]

| 上游发生了什么 | 客户端应看到什么 |
| --- | --- |
| CLI 回了能解析的 JSON，也报了 `max_tokens` | 保留截断语义，让消费端决定能否续写。固定适配器把这类结果映射为未完成，即使 JSON 合法也不能当作完整生成。[PR #2562（MERGED） · 截断反例][pr-2562-d4523270598] [停止状态映射][src-claude-cli-l138] |
| 订阅协议将工具命名空间压成单个名字 | 每次请求保存无歧义的映射，返回时恢复原命名空间和工具名，再作释放检查并交付 JSON 或事件流。无法唯一回译的名字应拒绝。工具调用也须保留供应方的失败终止原因。[PR #2563（MERGED） · 回译反例][pr-2563-d4523282021] [PR #2562（MERGED） · 工具与失败状态][pr-2562-d4568305503] |

实测范围也按路由记录。维护者曾用现有 Codex 和 GitHub 凭据基本连通，其余通道主要依靠夹具。后来整栈工具往返中 Codex 跑通，Copilot 当次收到 402，该次没有验证它的工具往返。[PR #2563（MERGED） · 实际账号覆盖][pr-2563-c6761288317] [PR #2563（MERGED） · 整栈验收范围][pr-2563]

[pr-2199]: https://github.com/oceanbase/powercontext/pull/2199
[pr-2264]: https://github.com/oceanbase/powercontext/pull/2264
[pr-2313]: https://github.com/oceanbase/powercontext/pull/2313
[pr-2307-c6568722349]: https://github.com/oceanbase/powercontext/pull/2307#issuecomment-6568722349 "AlexStocks · 绕过全部检查"
[pr-2630]: https://github.com/oceanbase/powercontext/pull/2630
[pr-2307-r5710255070]: https://github.com/oceanbase/powercontext/pull/2307#pullrequestreview-5710255070 "hidb4ai · They do not establish real-provider or real-Core acceptance."
[src-gateway-readme]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/gateway/README.md
[pr-2307]: https://github.com/oceanbase/powercontext/pull/2307
[pr-2457]: https://github.com/oceanbase/powercontext/pull/2457
[pr-2307-d4438631923]: https://github.com/oceanbase/powercontext/pull/2307#discussion_r4438631923
[is-2406-c6582117923]: https://github.com/oceanbase/powercontext/issues/2406#issuecomment-6582117923
[is-2420-c6589983206]: https://github.com/oceanbase/powercontext/issues/2420#issuecomment-6589983206
[pr-2429-c6910396020]: https://github.com/oceanbase/powercontext/pull/2429#issuecomment-6910396020 "frf12 · we will defer support for running it with enforcing inference protection and close this PR without merging."
[is-2420-c6910399314]: https://github.com/oceanbase/powercontext/issues/2420#issuecomment-6910399314
[src-subscriptions-l3]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/gateway/SUBSCRIPTIONS.md#L3-L15
[pr-2562-d4523270598]: https://github.com/oceanbase/powercontext/pull/2562#discussion_r4523270598
[src-claude-cli-l138]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/builtin/inference/claude_cli.py#L138-L159
[pr-2563-d4523282021]: https://github.com/oceanbase/powercontext/pull/2563#discussion_r4523282021
[pr-2562-d4568305503]: https://github.com/oceanbase/powercontext/pull/2562#discussion_r4568305503
[pr-2563-c6761288317]: https://github.com/oceanbase/powercontext/pull/2563#issuecomment-6761288317
[pr-2563]: https://github.com/oceanbase/powercontext/pull/2563
