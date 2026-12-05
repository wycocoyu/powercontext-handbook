# 编码与接口契约

## 把调用方做决定所需的信息传到最后一层

| 调用边界 | 必须保留的信息 | 历史经验 |
| --- | --- | --- |
| Server → SDK、宿主工具与诊断 | 服务是否可达、拒绝的业务原因、调用者能采取的恢复动作 | DSH 曾把可恢复的拒绝报成服务掉线。410 的游标过期可重新分页，428 缺少前置条件要回读版本。413 在该变更中有已公布的 Handoff 大小错误码。只按状态码分支却漏掉公开错误码列表，模型仍得不到正确原因。[PR #1883（MERGED）][pr-1883-c6052403240] [PR #1883（MERGED）][pr-1883-d4226085227] |
| 用户 → 插件宿主 → 写事务 | 当事人读到的正文修订和状态版本，以及这次事务实际提交的结果 | 插件预检成功后，另一个调用可以提交新版本。把 `revision`、`state_version` 带进实际写事务，陈旧的修改在那里失败。成功应返回自己的已提交快照，回读最新 head 可能取到别人的写入。[PR #2616（MERGED）][pr-2616-c6874613922] |
| Dashboard → 通用 HTTP 接口 | 值的重数、版本条件及返回的错误 | 将查询参数转成普通映射会丢掉第一个同名标签。评审分别对照多标签交集、并集和本应拒绝的重复单值参数。写标签时用标签接口读到的 ETag。[PR #2660（MERGED）][pr-2660-d4579299195] |
| HTTP 契约 → 生成绑定和模型工具 | 协议层存在的字段、允许调用者提供的字段各有范围 | Dify 的生成器和运行时曾各维护一份隐藏字段名单。只改一份，会出现界面有参数却不能提交，或部署字段进入模型输入。对照安装包中的真实声明和实际调用。[PR #1839（MERGED）][pr-1839-d4173005144] [公开 HTTP 契约][src-powercontext] |

MCP 替换正文用读取响应的 ETag 原样作 If-Match。412 后重读协调，428 补前置条件。即使 ETag 匹配，merged 或 retired Atomic 仍报 409 `invalid_memory_state`。遗忘另取状态版本，旧集合 CAS 被拒后不许去条件重放。 [PR #2553（MERGED） · 12-05 增量][v3-pr-2553] [替换契约][v3-powercontext-yaml-l4983-l4988] [业务码断言][v3-test-atomic-memory-replace-conflict-py-l76-l80] [MCP 的写入与重试说明][src-mcp-l129] [Atomic 更新与旧路由][src-atomic-memory]

## 先判断上一次动作是否可能发生，再决定能否重试

确定未发送才可在原时限内重新准入，交付不明就停止自动重发。收到响应后按实际绑定申请释放。[Gateway 的三种处置](../decisions/002-gateway-admission.md#评审怎样排除备选方案) [PR #2307（MERGED）][pr-2307-d4434179671] [PR #2307（MERGED）][pr-2307-d4438631923] [PR #2630（MERGED）][pr-2630] [Gateway 执行代码][src-executor]

持久写入也按事实恢复。审批成功后，所有者登记可能在恢复期间已被迁移任务补齐。相同候选、对应版本和已核实的同一所有者可完成重试。数据库中是另一个所有者时仍要报告冲突。独立 Ops 则给本机操作持久引用，丢掉响应后先查询原操作结果。两者判断重试安全的依据分别是数据库身份和操作记录。[PR #2787（MERGED）][pr-2787] [PR #2190（MERGED）][pr-2190] [Ops 恢复协议][src-local-server-ops]

## 路径先按所属平台解释，再用于绑定或序列化

- **工作区身份。** Windows 的盘符大小写和目录联接曾给同一工作区生成不同绑定键，未命中时甚至选了默认 Scope。在 POSIX 上，如果先消掉路径里的 `..`，再解析之前的符号链接，会指向另一个真实父目录。实现对原始绝对路径先作原生解析，失败时才作词法规范化。`bind`、`unbind` 和诊断必须得到同一身份。Windows 与 POSIX 在链接后跟父目录分量时各按原生结果断言。[PR #2043（MERGED）][pr-2043-d4306010304] [PR #2043（MERGED）][pr-2043-d4311053988]
- **资源名称。** Linux 的大小写不同可代表两个不同资源，Windows 与 macOS 的这套资源校验保留既定的大小写等价规则。这里约定的是受管资源布局，不能把同一条小写转换用于所有平台的路径。[PR #2471（MERGED）][pr-2471-d4476825263]
- **路径的传输格式。** Git 给出正斜杠，Windows 的原生路径字符串常用反斜杠。比对目录身份时用本机路径语义。若写进未加引号的环境文件，反斜杠又可能被解析器吃掉，须按该文件格式序列化。验证要经过实际读取它的解析器。[PR #2875（MERGED）][pr-2875-d4725021246] [PR #2304（MERGED）][pr-2304-d4420977986]
- **用户可选的导入根。** 知识库导入一路读到文件时仍须处在允许的目录树内。历史复核同时覆盖目标目录与祖先目录变为符号链接，要求在读取界外字节前拒绝。这里判定的是访问权限，不宜借用工作区绑定为缺失路径保留的回退。[PR #2658（MERGED）][pr-2658-d4587749611]

## 日志、公开回执和授权诊断各自保存什么

Gateway 记录尝试、释放、耗时与用量，排除正文、凭据和敏感路径。公开准备回执可缺席。Dashboard processing 片段超时时看 reason 与实际 deadline，区分三秒到期、内部读失败及期限未到抛超时。片段仍返回不可缓存的空错误响应，警告本身无法定位根因。 [PR #3054（MERGED） · 12-05 增量][v3-pr-3054] [三种原因][v3-observability-md-l96-l101] [PR #2506（MERGED）][pr-2506-r5802353846] [PR #2258（MERGED）][pr-2258] [网关证据字段][src-gateway-evidence]

逐段核查召回质量使用[按 Scope 受权的诊断存储](../decisions/005-preparation-receipts.md#同一次执行如何供运维查看)。Source 归档另须保留工作目录等精确证据，其他记录仍检查路径与凭据。 [PR #2664（MERGED）][pr-2664] [Issue #2689（OPEN）][is-2689] [PR #2940（OPEN）][pr-2940-r6143756687] [PR #2572（MERGED）][pr-2572-r5839708751]

## 插件配置和 Server 配置各有所有者

宿主解释事件和本轮身份，消费共享 lifecycle 的完整返回值，保留用户审批。Antigravity 分支沿用 `submitted.agent_context`，已解析 Scope 的回合即使无召回正文也能收到 `record_task_outcome` 指引，真正完成或明确中断才记录。没有 Gateway 路由就省去召回开关，重载用宿主公开入口。doctor 保留安装与连接检查，抽取调度由 Server 诊断。MiniMax 的两处 MCP 连接须逐项核实。Server 持有模型和后端，插件分块策略归插件存储，Scope 已建而配置失败可用同一幂等键补写。 [PR #2876（OPEN） · 12-05 增量][v3-pr-2876] [共享返回值][v3-user-prompt-submit-py-l138-l144] [Antigravity 消费端][v3-hook-py-l292-l319] [PR #2205（MERGED）][pr-2205-d4360397867] [PR #2205（MERGED）][pr-2205-d4426316167] [插件开发接口][src-plugins] [插件业务配置的归属][src-2579-plugin-reload-and-apis]

同一份验收也可能运行两个模型服务。ZCode 活体验收分别输入宿主模型配置和 Server 生成配置，分别记录真正被选中的模型与服务行为。宿主能产生回复只验证了前一条链，自动抽取还要找到引用已采集 Source 的新记忆。[宿主与 Server 的验收配置][src-acceptance-readme]

## 让生成物检查能证明它确实比过

修改共享源后，在合并结果上重新生成所有已登记消费端及安装副本，再查漂移。[Dify 与宿主生成的实例](../practices/engineering-and-delivery.md#在合并后的契约上重新生成) [PR #1783（MERGED）][pr-1783-c6097416130] [PR #2875（MERGED）][pr-2875-d4725303856] [主干生成约定][src-agents]

迁移资源还有一道历史检查。省略 `--base-ref` 表示只做结构自检。**显式给空字符串或纯空白**必须失败。CI 声称检查冻结历史时，要解析实际基线、比对成功后打印提交标识。PR 曾因把空值当成未指定而在完全没比过历史时返回成功。验收应覆盖省略、显式空值、真实基线以及篡改冻结资源四种输入。[PR #2713（MERGED）][pr-2713-d4613955724] [PR #2713（MERGED）][pr-2713-d4624292819] [基线检查实现][src-schema-release]

[pr-1883-c6052403240]: https://github.com/oceanbase/powercontext/pull/1883#issuecomment-6052403240
[pr-1883-d4226085227]: https://github.com/oceanbase/powercontext/pull/1883#discussion_r4226085227
[pr-2616-c6874613922]: https://github.com/oceanbase/powercontext/pull/2616#issuecomment-6874613922
[pr-2660-d4579299195]: https://github.com/oceanbase/powercontext/pull/2660#discussion_r4579299195
[pr-1839-d4173005144]: https://github.com/oceanbase/powercontext/pull/1839#discussion_r4173005144
[src-powercontext]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/openapi/powercontext.yaml
[src-mcp-l129]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/server/mcp.py#L129-L139
[src-atomic-memory]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/workflows/atomic-memory.md
[pr-2307-d4434179671]: https://github.com/oceanbase/powercontext/pull/2307#discussion_r4434179671
[pr-2307-d4438631923]: https://github.com/oceanbase/powercontext/pull/2307#discussion_r4438631923
[pr-2630]: https://github.com/oceanbase/powercontext/pull/2630
[src-executor]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/gateway/crates/pc-gateway-core/src/executor.rs
[pr-2787]: https://github.com/oceanbase/powercontext/pull/2787
[pr-2190]: https://github.com/oceanbase/powercontext/pull/2190
[src-local-server-ops]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/operate/local-server-ops.md
[pr-2043-d4306010304]: https://github.com/oceanbase/powercontext/pull/2043#discussion_r4306010304
[pr-2043-d4311053988]: https://github.com/oceanbase/powercontext/pull/2043#discussion_r4311053988
[pr-2471-d4476825263]: https://github.com/oceanbase/powercontext/pull/2471#discussion_r4476825263
[pr-2875-d4725021246]: https://github.com/oceanbase/powercontext/pull/2875#discussion_r4725021246
[pr-2304-d4420977986]: https://github.com/oceanbase/powercontext/pull/2304#discussion_r4420977986
[pr-2658-d4587749611]: https://github.com/oceanbase/powercontext/pull/2658#discussion_r4587749611
[pr-2506-r5802353846]: https://github.com/oceanbase/powercontext/pull/2506#pullrequestreview-5802353846
[pr-2258]: https://github.com/oceanbase/powercontext/pull/2258
[src-gateway-evidence]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/operate/gateway-evidence.md
[pr-2664]: https://github.com/oceanbase/powercontext/pull/2664
[is-2689]: https://github.com/oceanbase/powercontext/issues/2689
[pr-2940-r6143756687]: https://github.com/oceanbase/powercontext/pull/2940#pullrequestreview-6143756687
[pr-2572-r5839708751]: https://github.com/oceanbase/powercontext/pull/2572#pullrequestreview-5839708751
[pr-2205-d4360397867]: https://github.com/oceanbase/powercontext/pull/2205#discussion_r4360397867
[pr-2205-d4426316167]: https://github.com/oceanbase/powercontext/pull/2205#discussion_r4426316167
[src-plugins]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/develop/plugins.md
[src-2579-plugin-reload-and-apis]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/rfcs/2579-plugin-reload-and-apis.md
[src-acceptance-readme]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/integrations/zcode/acceptance/README.md
[pr-1783-c6097416130]: https://github.com/oceanbase/powercontext/pull/1783#issuecomment-6097416130
[pr-2875-d4725303856]: https://github.com/oceanbase/powercontext/pull/2875#discussion_r4725303856
[src-agents]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/AGENTS.md
[pr-2713-d4613955724]: https://github.com/oceanbase/powercontext/pull/2713#discussion_r4613955724
[pr-2713-d4624292819]: https://github.com/oceanbase/powercontext/pull/2713#discussion_r4624292819
[src-schema-release]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/scripts/schema_release.py
[v3-pr-2553]: https://github.com/oceanbase/powercontext/pull/2553
[v3-powercontext-yaml-l4983-l4988]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/openapi/powercontext.yaml#L4983-L4988
[v3-test-atomic-memory-replace-conflict-py-l76-l80]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/tests/e2e/test_atomic_memory_replace_conflict.py#L76-L80
[v3-pr-3054]: https://github.com/oceanbase/powercontext/pull/3054
[v3-observability-md-l96-l101]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/docs/en/docs/operate/observability.md#L96-L101
[v3-pr-2876]: https://github.com/oceanbase/powercontext/pull/2876
[v3-user-prompt-submit-py-l138-l144]: https://github.com/oceanbase/powercontext/blob/489ca7d095dce4529f2925b7891229cb516f07a9/src/powercontext_integration_lifecycle/user_prompt_submit.py#L138-L144
[v3-hook-py-l292-l319]: https://github.com/oceanbase/powercontext/blob/489ca7d095dce4529f2925b7891229cb516f07a9/integrations/antigravity/plugins/powercontext/hooks/hook.py#L292-L319
