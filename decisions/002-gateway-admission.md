# 002　Gateway 在发送和释放前分别向 Core 取准入决定

## 决策背景

模型请求离开本机之后，供应方可能已经开始生成或计费。收到响应后，Gateway 又面临另一个决定，即内容能否交给客户端。单次请求开头的授权，无法覆盖第二个时点的内容、授权状态或目标变化。设计将模型流量交给独立 Rust 执行器，Core 保留隐私、容量及准入策略。包含多项 Core 改动的大 PR 关闭后，精确复用与最终载荷准入另行合入，给执行器提供可检查的接口。[PR #2199（MERGED）](https://github.com/oceanbase/powercontext/pull/2199) [PR #2264（CLOSED，未合入）](https://github.com/oceanbase/powercontext/pull/2264) [PR #2313（MERGED）](https://github.com/oceanbase/powercontext/pull/2313)

## 评审怎样排除备选方案

- **把检查错误一律当成 Core 离线。** AlexStocks 在一个待审版本记录了“gate 返回非 2xx 被判成 `GateUnavailable` → 走 `PassthroughWithoutMemory`，绕过全部检查”。这里 Core 已经作答。把明确拒绝归类成不可达，会让降级配置改变授权决定。[PR #2307（MERGED） · 四项复核](https://github.com/oceanbase/powercontext/pull/2307#issuecomment-6568722349 "AlexStocks · 绕过全部检查")
- **分别配置检查的目标和实际发送的地址。** 审过目标 A 的请求仍可能发往另一个地址。后续实现从 Core 对最终载荷的特权准入结果取得目标和协议，并核对模型，使策略判断和真实发送指向同一处。[PR #2630（MERGED）](https://github.com/oceanbase/powercontext/pull/2630)
- **交付不明就重新发送。** 超时或收到部分响应时，调用方缺的是结果，供应方可能已执行。只允许执行器在能证明上次尚未发出时，在原截止时间内再次申请准入并重试。[PR #2307（MERGED） · 执行器实测](https://github.com/oceanbase/powercontext/pull/2307#pullrequestreview-5710255070 "hidb4ai · They do not establish real-provider or real-Core acceptance.") [主干的重试与取消说明](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/gateway/README.md)

## 拍板与依据

先检查最终请求，获准后才发送。收到响应先缓冲，再用与本次发送绑定的身份检查能否释放。流式接口也要在批准后回放，拒绝释放时取消上游并扣留内容。外部只看 HTTP 成功、凭据可用或本地缓存命中，都不足以代替 Core 的决定。设计落地后，Gateway 又补上对非强制模式的支持。可信 Core 明示非强制时可接受未完全覆盖的隐私检查，仍检查阶段、绑定、有效期和拒绝结果。[PR #2307（MERGED）](https://github.com/oceanbase/powercontext/pull/2307) [PR #2457（MERGED）](https://github.com/oceanbase/powercontext/pull/2457) [主干的请求与响应路径](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/gateway/README.md)

## 两处有意保留的边界

Core 确实不可达时，默认暂停流量。部署显式配置 `PC_GATEWAY_DEGRADE=passthrough`，且 Core 的保护设置允许时，才可作带标记的透传。鉴权失败、明确拒绝和畸形的检查响应没有这个待遇。工具循环则可以复用已经准备的原字节和位置，每次实际发送、释放仍要检查。frf12 当时要求宿主提供稳定的会话标识。关于后来增加的进程内重放键及其隔离限制，见[跨端协同](../practices/cross-surface-coordination.md#哪些对齐应当另开一单)。[PR #2307（MERGED） · 拒绝与断线](https://github.com/oceanbase/powercontext/pull/2307#discussion_r4438631923) [Issue #2406（CLOSED） · 更正范围与身份条件](https://github.com/oceanbase/powercontext/issues/2406#issuecomment-6582117923) [主干的断线规则](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/gateway/README.md)

未修改的 Codex 是另一个反例。frf12 起先同意在目标上补输出上限、为可核实来源的加密项设计显式许可。后来非强制路径已经可用，维护者决定延期强制保护模式下的支持。Issue 按不再计划关闭，配套 PR 关闭未合入。鉴权和 Scope 授权仍独立生效。这条讨论留下了取舍理由，也限定了哪些能力可以写入使用说明。[Issue #2420（CLOSED） · 最初接受的设计](https://github.com/oceanbase/powercontext/issues/2420#issuecomment-6589983206) [PR #2429（CLOSED，未合入） · 关闭未合入的决定](https://github.com/oceanbase/powercontext/pull/2429#issuecomment-6910396020 "frf12 · we will defer support for running it with enforcing inference protection and close this PR without merging.") [Issue #2420（CLOSED） · 延期结案](https://github.com/oceanbase/powercontext/issues/2420#issuecomment-6910399314)
