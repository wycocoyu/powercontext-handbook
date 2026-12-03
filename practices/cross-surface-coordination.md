# 跨端协同与界面演进

## 先找到实际调用者

同一个 Server 对象可能从 Python SDK、HTTP、MCP、Gateway、Desktop 或插件页面访问。这些入口不必展示相同工具，但已经承诺的行为必须能从各自的公开入口走通。准备回执从顶层字段收敛到可选回执时，维护者点名 OpenAPI、生成绑定、SDK、Desktop、Dify 和文档。Desktop 还需要按新契约重新核实兼容配置。相反，OpenCode 能展示候选记录，在集成清单中仍可声明为只读。可见、能调用和有权改变状态是三个不同的断言。[Issue #2235（CLOSED） · 回执方案定案][is-2235-c6399038216] [PR #2258（MERGED）][pr-2258] [PR #1416（MERGED）][pr-1416]

## 看影响决定本次改到哪里

| 改动 | 本次必须打通的路径 | 可以独立交付的部分 |
| --- | --- | --- |
| Core 增加最终载荷检查 | 独立可审的 Core 契约提供精确复用、授权重验与检查，Rust 执行器在实际发送和释放处消费结果。组合验证要写清双方提交与通信方式。 | 原组合 PR 拆开后，私有套接字监听、内部编码及评测可以单独审查。执行器未接入前，只能声明 Core 子功能。[PR #2264（CLOSED，未合入）][pr-2264] [PR #2313（MERGED）][pr-2313] [PR #2307（MERGED） · 组合进程验证][pr-2307-r5710416578] |
| Desktop 管理个人 Server | 先在独立 Ops 实现绑定目标、计划、操作引用和恢复，再由原生桥接调用。管理现有库用目标 Server 自己的兼容检查。 | 桥接、下载、安装、修复和平台实装可以分步。打包配置合入时仍区分已验证资源与已发布平台。[PR #2190（MERGED）][pr-2190] [PR #2286（MERGED） · 快照准入与平台边界][pr-2286-r5692193445] [PR #2503（MERGED）][pr-2503] |
| 知识库插件提供网页编辑 | 页面经宿主桥调用带修订前置条件的公共 Artifact 接口。编辑产生新的修订与来源证据。前端源、锁文件和 Server 真正提供的构建资源一起提交。 | 框架先提供插件通用能力，业务插件再实现文档编辑与检索。frf12 建议业务插件的 OCR 与浏览器套件随插件变更及全量验证选中，无关核心改动无需一律触发，并标明这是非阻塞建议。[PR #2660（MERGED）][pr-2660] [PR #2658（MERGED）][pr-2658] [PR #2658（MERGED） · 业务插件测试范围][pr-2658-d4583160987] [主干的页面交付约定][src-knowledge-base-readme] |

## 共用流程，保留宿主能观察到的差异

`integrations/capabilities.toml` 按宿主、框架适配器和评测工具区分能力。`released`、`master_only`、`experimental`、`proposed`、`unsupported` 各有含义。维护者让简洁的双语矩阵从受维护的清单生成，证据留在清单。能从注册表得到的能力优先核对注册表。一个目录存在、一份全局工具描述生成成功，都不足以标记某宿主支持。曾有方案给 DSH、OpenClaw、OpenCode、Pi 都生成 14 个操作，评审原话是“生成工具时忽略了 target 能力”。这份 PR 关闭未合入。[PR #1416（MERGED） · 清单维护方式][pr-1416-r5087811384] [PR #1691（CLOSED，未合入） · 四个宿主工具同形][pr-1691-d4089208697] [主干的清单与状态定义][src-capabilities]

可以共享的例子是 Claude Code 与 Codex 的提示处理。两者都解析 Scope、读取启动回执、准备上下文、采集提示。各自在入口把宿主负载翻译成同一个事件，各自保留 `prompt_id` 或 `turn_id`。跨端 Handoff 也允许接受一对已验证宿主先行。协议固定对象与接收回执，UI 和可用工具随宿主声明。[PR #2682（MERGED）][pr-2682] [Issue #1358（CLOSED）][is-1358]

## 哪些“对齐”应当另开一单

Gateway 修复工具循环重复召回时，一度想把采集时机也纳入。frf12 的修正把它拆开，保留每次实际发送的检查，只在可信的新用户消息边界准备。明确会话标识的客户端先支持，再为有真实稳定标识的 Codex、Claude Code、OpenCode 做首批适配。其余工具各自核实。这次修复要求宿主提供稳定的会话标识，其他宿主的接入可另行验证。[Issue #2406（CLOSED） · 更正范围与身份条件][is-2406-c6582117923] [Issue #2406（CLOSED） · 首批适配与后续范围][is-2406-c6587893928]

固定版本还支持一种范围更窄的复用。没有有效会话头时，携带完整历史的请求可按入口、模型、开头指令和首条用户消息生成重放键，只在当前 Gateway 进程内复用准备结果。开头相同的会话可能共用这个键，需要隔离时应传显式会话标识。每次发送和释放仍按准入规则执行。[固定版本的会话识别规则][src-deploy-server-l198]

还有一种可直接判定的跨端差异。Cindy 按 UTF-16 码元计算提示长度。评审用其打包后的工作进程输入 5,000 个表情符号，实际有 10,000 个码元，召回跳过而采集成功。hidb4ai 核对基线与 PR 中的 Cindy 文件内容相同，把这个差异明确列为非阻塞后续工作。正文仍应缩小“统一规则”的覆盖声明。[PR #2252（MERGED） · 共享夹具的覆盖缺口][pr-2252-d4420272000] [PR #2252（MERGED） · 打包宿主复核][pr-2252-d4420963840]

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
