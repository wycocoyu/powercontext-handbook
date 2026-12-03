# 010　用缓存前缀抽取 Atomic Memory 时，哪些内容可以作证

## 精确复用什么

前台工具续轮可以重放已经准备的上下文。后台抽取发生在用户回合结束后，目的是为这次采集的 Source 生成记忆。终止响应获准释放后，Gateway 在内存中短暂保留实际发给模型的请求、可重放的响应输出和注入位置。Source 元数据用短期不透明句柄指向前缀，并记录估价所需的 token 数。窗口恰好覆盖完整一轮时，Core 才能凭句柄让 Gateway 在同一前缀末尾追加抽取指令。发出的请求仍需检查。[前缀保留内容与绑定][src-prefix-store-l15] [Core 的选择与普通抽取][src-prefixed-extraction-l15] [前台重放与准入](002-gateway-admission.md#两处有意保留的边界)

## 本轮允许引用什么

模型曾把注入提示里的旧记忆写成这轮的新事实，还给了一个真实存在的 Source ID。评审用模拟回复跑到落库才发现，该 Source 根本没有这条事实。抽取只能引用本轮实际采集、可按 Source 核对的内容。工具结果若有缺段，或重试时得到不同的分片，不能拿前缀补齐出处。引用需要能在注入前采集的本轮材料中核对。指令排除注入的旧内容，本轮工具参数、结果或错误随 Source 保存。只有属于同一轮且顺序完整的分片能走前缀路径，否则用已存 Source 普通抽取。[同一轮的分片与句柄][src-prefixed-extraction-l96] [PR #2435（MERGED） · 有效 ID 与实际出处][pr-2435-d4455178440] [PR #2435（MERGED） · 完整采集的取舍][pr-2435-c6653005788] [PR #2435（MERGED） · 分片重试的边界][pr-2435-c6986882558]

## 何时值得复用

作者曾在第二个 Scope 对相同 Source 做普通抽取。以下是当次实验的输入等价 token，缓存输入按普通输入的 0.1 折算。[PR #2435（MERGED） · 两条路径对照实测][pr-2435]

| 本轮材料 | 复用前缀 | 普通抽取 | 成本判断 |
| --- | ---: | ---: | --- |
| 2.6 KB，无工具输出 | 约 2,477 | 1,992 | 走普通抽取 |
| 8.9 KB，读过三个文件 | 约 3,217 | 4,104 | 可复用前缀 |

固定版先估算追加指令、未缓存输入和折价的缓存输入。句柄过期、无法匹配完整回合、缺少计数或估价没有节省时，Core 用同一批 Source 普通抽取。历史实验用过后来移出该 PR 的加密回执，因此这组数字只说明当时两种输入的成本差，不能证明当前强制模式可用。超大 Source 在低输入预算下的恢复也仍有已知限制。[成本判断和拒绝条件][src-prefixed-extraction-l144] [PR #2435（MERGED）][pr-2435] [PR #2435（MERGED） · 最终复核范围][pr-2435-r5969662180]

跨用户轮持久重放另有开放提案。在受审提交 `a9e6ba84`，短会话能重放，进程内滚动保存仍会丢掉较早的块。评估跨轮历史时，应单独核对持久性和两次准入。[进程内重放的适用范围](../practices/cross-surface-coordination.md#哪些对齐应当另开一单) [PR #2864（OPEN） · 开放提案的受审版本][pr-2864-r6090262894]

[src-prefix-store-l15]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/gateway/crates/pc-gateway-core/src/prefix_store.rs#L15-L45
[src-prefixed-extraction-l15]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/builtin/artifacts/atomic_memory/prefixed_extraction.py#L15-L28
[src-prefixed-extraction-l96]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/builtin/artifacts/atomic_memory/prefixed_extraction.py#L96-L117
[pr-2435-d4455178440]: https://github.com/oceanbase/powercontext/pull/2435#discussion_r4455178440
[pr-2435-c6653005788]: https://github.com/oceanbase/powercontext/pull/2435#issuecomment-6653005788
[pr-2435-c6986882558]: https://github.com/oceanbase/powercontext/pull/2435#issuecomment-6986882558
[pr-2435]: https://github.com/oceanbase/powercontext/pull/2435
[src-prefixed-extraction-l144]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/builtin/artifacts/atomic_memory/prefixed_extraction.py#L144-L174
[pr-2435-r5969662180]: https://github.com/oceanbase/powercontext/pull/2435#pullrequestreview-5969662180
[pr-2864-r6090262894]: https://github.com/oceanbase/powercontext/pull/2864#pullrequestreview-6090262894
