# 跨端协同与界面演进

## 先找到实际调用者

从本次承诺的入口找消费端。准备回执改字段须同步 OpenAPI、绑定、SDK、Desktop、Dify 和文档。OpenCode 即使能展示候选，也可只声明只读能力。 [Issue #2235（CLOSED） · 回执方案定案][is-2235-c6399038216] [PR #2258（MERGED）][pr-2258] [PR #1416（MERGED）][pr-1416]

## 看影响决定本次改到哪里

| 改动 | 本次必须打通的路径 | 可以独立交付的部分 |
| --- | --- | --- |
| Core 增加最终载荷检查 | 独立可审的 Core 契约提供精确复用、授权重验与检查，Rust 执行器在实际发送和释放处消费结果。组合验证要写清双方提交与通信方式。 | 原组合 PR 拆开后，私有套接字监听、内部编码及评测可以单独审查。执行器未接入前，只能声明 Core 子功能。[PR #2264（CLOSED，未合入）][pr-2264] [PR #2313（MERGED）][pr-2313] [PR #2307（MERGED） · 组合进程验证][pr-2307-r5710416578] |
| Desktop 管理个人 Server | 先在独立 Ops 实现绑定目标、计划、操作引用和恢复，再由原生桥接调用。管理现有库用目标 Server 自己的兼容检查。 | 桥接、下载、安装、修复和平台实装可以分步。打包配置合入时仍区分已验证资源与已发布平台。[PR #2190（MERGED）][pr-2190] [PR #2286（MERGED） · 快照准入与平台边界][pr-2286-r5692193445] [PR #2503（MERGED）][pr-2503] |
| 知识库插件提供网页编辑 | 页面经宿主桥调用带修订前置条件的公共 Artifact 接口。编辑产生新的修订与来源证据。前端源、锁文件和 Server 真正提供的构建资源一起提交。 | 框架先提供插件通用能力，业务插件再实现文档编辑与检索。frf12 建议业务插件的 OCR 与浏览器套件随插件变更及全量验证选中，无关核心改动无需一律触发，并标明这是非阻塞建议。[PR #2660（MERGED）][pr-2660] [PR #2658（MERGED）][pr-2658] [PR #2658（MERGED） · 业务插件测试范围][pr-2658-d4583160987] [主干的页面交付约定][src-knowledge-base-readme] |

## 共用流程，保留宿主能观察到的差异

能力优先从目标的注册入口核对。旧提案从全局表给四端各生成 14 项工具，因漏掉目标过滤而关闭。[状态词与版本](../domain/glossary-and-concepts.md#scopetargetcapability-matrix-各回答什么)由能力清单说明。 [PR #1416（MERGED） · 清单维护方式][pr-1416-r5087811384] [PR #1691（CLOSED，未合入） · 四个宿主工具同形][pr-1691-d4089208697] [主干的清单与状态定义][src-capabilities]

Claude Code 与 Codex 共用提示处理，分别提供 prompt_id 或 turn_id。跨端 Handoff 可先验一对宿主。[宿主配置和共享结果](../rules/coding-and-contracts.md#插件配置和-server-配置各有所有者)按承诺逐端核对。 [PR #2682（MERGED）][pr-2682] [Issue #1358（CLOSED）][is-1358]

**Antigravity 的版本边界。** [PR #2872（MERGED） · 12-05 增量][v3-pr-2872] 合入的宿主入口已由 [PR #3058（MERGED） · 12-05 增量][v3-pr-3058] 在主干 `bb7cedf2d` 撤回，该版没有 `powercontext setup antigravity` 入口。[PR #2876（OPEN） · 12-05 增量][v3-pr-2876] 在 `489ca7d09` 完成分支测试，当前仍开放。分支清单中的 `master_only` 只描述拟合入内容。 [分支声明][v3-capabilities-toml-l1107-l1110]

## 哪些“对齐”应当另开一单

工具循环只在可信的新用户回合重新准备。稳定会话标识已验证的宿主先接入，采集时机另审。 [Issue #2406（CLOSED） · 更正范围与身份条件][is-2406-c6582117923] [Issue #2406（CLOSED） · 首批适配与后续范围][is-2406-c6587893928]

**12-05 的 Gateway 路由。** DSH 按当步模型选择路由。走 Gateway 时，插件停召回与采集、隐藏 MCP 工具并略去系统指引，companion memory 对本会话暂停。解析成功以 `X-PowerContext-Scope-ID` 对齐 /pc 工具的 Scope。失败时携带 `X-PowerContext-Turn: internal`，仅转发，避免写入默认 Scope。切模型首步工具可能滞后，用过插件召回须另开会话。OpenCode 在关闭插件召回时只向指定 provider 发送 Session Scope，缺少可传的 Scope 可落到 Gateway 默认 Scope。 [PR #3020（MERGED） · 12-05 增量][v3-pr-3020] [DSH 路由行为][v3-dsh-md-l819-l846] [PR #2903（MERGED） · 12-05 增量][v3-pr-2903] [PR #3024（MERGED） · 12-05 增量][v3-pr-3024] [OpenCode 回退][v3-opencode-md-l124-l142]

固定版本还支持一种范围更窄的复用。没有有效会话头时，携带完整历史的请求可按入口、模型、开头指令和首条用户消息生成重放键，只在当前 Gateway 进程内复用准备结果。开头相同的会话可能共用这个键，需要隔离时应传显式会话标识。每次发送和释放仍按准入规则执行。[固定版本的会话识别规则][src-deploy-server-l198]

旧受审版 Cindy 的打包 worker 输入 5,000 个表情时，10,000 个 UTF-16 码元使召回跳过、采集成功。该轮列为非阻塞。12-02 的提示钩子已调用有界查询，12-05 与 DSH 共用生成源，按字符和 UTF-8 字节各 8192 保留尾部，采集另查长度。 [PR #2860（MERGED） · 12-05 增量][v3-pr-2860] [旧快照已调用 helper][v3-worker-ts-l195-l207] [共享边界][v3-recall-query-ts-l19-l39] [PR #2252（MERGED） · 共享夹具的覆盖缺口][pr-2252-d4420272000] [PR #2252（MERGED） · 打包宿主复核][pr-2252-d4420963840]

分叉会话与子代理的写入又有不同边界。在仍开放的 Hermes 相关 Issue 中，AlexStocks 要求从消费端看到哪些数据实际写入、哪些被抑制，保留检查点能力也不得重新开启普通写入。报告区分了缺少抑制检查与已证实的数据泄漏，也明确固定模型的宿主测试不能给真实模型或 Gateway 作验收。这是待满足的验收要求，不能登记成全端已经实现。[Issue #2560（OPEN） · 分叉会话验收条件][is-2560-c7214709910]

[is-2235-c6399038216]: https://github.com/oceanbase/powercontext/issues/2235#issuecomment-6399038216 "AlexStocks · an absent Receipt does not imply that no fallback occurred."
[pr-2258]: https://github.com/oceanbase/powercontext/pull/2258
[pr-1416]: https://github.com/oceanbase/powercontext/pull/1416
[pr-2264]: https://github.com/oceanbase/powercontext/pull/2264
[pr-2313]: https://github.com/oceanbase/powercontext/pull/2313
[pr-2307-r5710416578]: https://github.com/oceanbase/powercontext/pull/2307#pullrequestreview-5710416578
[pr-2190]: https://github.com/oceanbase/powercontext/pull/2190
[pr-2286-r5692193445]: https://github.com/oceanbase/powercontext/pull/2286#pullrequestreview-5692193445
[pr-2503]: https://github.com/oceanbase/powercontext/pull/2503
[pr-2660]: https://github.com/oceanbase/powercontext/pull/2660
[pr-2658]: https://github.com/oceanbase/powercontext/pull/2658
[pr-2658-d4583160987]: https://github.com/oceanbase/powercontext/pull/2658#discussion_r4583160987
[src-knowledge-base-readme]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/frontend/knowledge-base/README.md
[pr-1416-r5087811384]: https://github.com/oceanbase/powercontext/pull/1416#pullrequestreview-5087811384 "PsiACE · Prefer collecting capabilities from actual registration surfaces where practical"
[pr-1691-d4089208697]: https://github.com/oceanbase/powercontext/pull/1691#discussion_r4089208697 "Alanxtl · 生成工具时忽略了 target 能力"
[src-capabilities]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/integrations/capabilities.toml
[pr-2682]: https://github.com/oceanbase/powercontext/pull/2682
[is-1358]: https://github.com/oceanbase/powercontext/issues/1358
[is-2406-c6582117923]: https://github.com/oceanbase/powercontext/issues/2406#issuecomment-6582117923
[is-2406-c6587893928]: https://github.com/oceanbase/powercontext/issues/2406#issuecomment-6587893928 "frf12 · 需要逐个确认身份契约后再加入协议范围明确的 adapter 或宿主插件"
[src-deploy-server-l198]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/operate/deploy-server.md#L198-L213
[pr-2252-d4420272000]: https://github.com/oceanbase/powercontext/pull/2252#discussion_r4420272000
[pr-2252-d4420963840]: https://github.com/oceanbase/powercontext/pull/2252#discussion_r4420963840
[is-2560-c7214709910]: https://github.com/oceanbase/powercontext/issues/2560#issuecomment-7214709910
[v3-pr-2872]: https://github.com/oceanbase/powercontext/pull/2872
[v3-pr-3058]: https://github.com/oceanbase/powercontext/pull/3058
[v3-pr-2876]: https://github.com/oceanbase/powercontext/pull/2876
[v3-capabilities-toml-l1107-l1110]: https://github.com/oceanbase/powercontext/blob/489ca7d095dce4529f2925b7891229cb516f07a9/integrations/capabilities.toml#L1107-L1110
[v3-pr-3020]: https://github.com/oceanbase/powercontext/pull/3020
[v3-dsh-md-l819-l846]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/docs/en/docs/integrations/dsh.md#L819-L846
[v3-pr-2903]: https://github.com/oceanbase/powercontext/pull/2903
[v3-pr-3024]: https://github.com/oceanbase/powercontext/pull/3024
[v3-opencode-md-l124-l142]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/docs/en/docs/integrations/opencode.md#L124-L142
[v3-pr-2860]: https://github.com/oceanbase/powercontext/pull/2860
[v3-worker-ts-l195-l207]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/integrations/cindy/src/worker.ts#L195-L207
[v3-recall-query-ts-l19-l39]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/integrations/lifecycle/recall-query.ts#L19-L39
