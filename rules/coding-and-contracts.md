# 编码与接口契约

## 把调用方做决定所需的信息传到最后一层

| 调用边界 | 必须保留的信息 | 历史经验 |
| --- | --- | --- |
| Server → SDK、宿主工具与诊断 | 服务是否可达、拒绝的业务原因、调用者能采取的恢复动作 | DSH 曾把可恢复的拒绝报成服务掉线。410 的游标过期可重新分页，428 缺少前置条件要回读版本。413 在该变更中有已公布的 Handoff 大小错误码。只按状态码分支却漏掉公开错误码列表，模型仍得不到正确原因。[PR #1883（MERGED）](https://github.com/oceanbase/powercontext/pull/1883#issuecomment-6052403240) [PR #1883（MERGED）](https://github.com/oceanbase/powercontext/pull/1883#discussion_r4226085227) |
| 用户 → 插件宿主 → 写事务 | 当事人读到的正文修订和状态版本，以及这次事务实际提交的结果 | 插件预检成功后，另一个调用可以提交新版本。把 `revision`、`state_version` 带进实际写事务，陈旧的修改在那里失败。成功应返回自己的已提交快照，回读最新 head 可能取到别人的写入。[PR #2616（MERGED）](https://github.com/oceanbase/powercontext/pull/2616#issuecomment-6874613922) |
| Dashboard → 通用 HTTP 接口 | 值的重数、版本条件及返回的错误 | 将查询参数转成普通映射会丢掉第一个同名标签。评审分别对照多标签交集、并集和本应拒绝的重复单值参数。写标签时用标签接口读到的 ETag。[PR #2660（MERGED）](https://github.com/oceanbase/powercontext/pull/2660#discussion_r4579299195) |
| HTTP 契约 → 生成绑定和模型工具 | 协议层存在的字段、允许调用者提供的字段各有范围 | Dify 的生成器和运行时曾各维护一份隐藏字段名单。只改一份，会出现界面有参数却不能提交，或部署字段进入模型输入。对照安装包中的真实声明和实际调用。[PR #1839（MERGED）](https://github.com/oceanbase/powercontext/pull/1839#discussion_r4173005144) [公开 HTTP 契约](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/openapi/powercontext.yaml) |

MCP 调用者修改正文时，将读取响应的 ETag 原样作为 `If-Match` 传回。412 后重新读取和协调内容，428 则先补齐前置条件。遗忘操作另取状态版本。旧集合 CAS 被拒绝时，不可删除条件后把请求重放成无条件写入。[MCP 的写入与重试说明](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/server/mcp.py#L129-L139) [Atomic 更新与旧路由](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/workflows/atomic-memory.md)

## 先判断上一次动作是否可能发生，再决定能否重试

Gateway 对确定未发送的尝试，可在原有时限内重新向 Core 申请准入。策略可能已撤销，须用新裁决。交给上游后结果不明，就返回不确定状态，避免重复生成或计费。上游已经返回时，还要用实际发送的绑定经过释放检查。Core 明确拒绝、身份校验失败与真正不可达也要分开处理。[PR #2307（MERGED）](https://github.com/oceanbase/powercontext/pull/2307#discussion_r4434179671) [PR #2307（MERGED）](https://github.com/oceanbase/powercontext/pull/2307#discussion_r4438631923) [PR #2630（MERGED）](https://github.com/oceanbase/powercontext/pull/2630) [Gateway 执行代码](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/gateway/crates/pc-gateway-core/src/executor.rs)

持久写入也按事实恢复。审批成功后，所有者登记可能在恢复期间已被迁移任务补齐。相同候选、对应版本和已核实的同一所有者可完成重试。数据库中是另一个所有者时仍要报告冲突。独立 Ops 则给本机操作持久引用，丢掉响应后先查询原操作结果。两者判断重试安全的依据分别是数据库身份和操作记录。[PR #2787（MERGED）](https://github.com/oceanbase/powercontext/pull/2787) [PR #2190（MERGED）](https://github.com/oceanbase/powercontext/pull/2190) [Ops 恢复协议](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/operate/local-server-ops.md)

## 路径先按所属平台解释，再用于绑定或序列化

- **工作区身份。** Windows 的盘符大小写和目录联接曾给同一工作区生成不同绑定键，未命中时甚至选了默认 Scope。在 POSIX 上，如果先消掉路径里的 `..`，再解析之前的符号链接，会指向另一个真实父目录。实现对原始绝对路径先作原生解析，失败时才作词法规范化。`bind`、`unbind` 和诊断必须得到同一身份。Windows 与 POSIX 在链接后跟父目录分量时各按原生结果断言。[PR #2043（MERGED）](https://github.com/oceanbase/powercontext/pull/2043#discussion_r4306010304) [PR #2043（MERGED）](https://github.com/oceanbase/powercontext/pull/2043#discussion_r4311053988)
- **资源名称。** Linux 的大小写不同可代表两个不同资源，Windows 与 macOS 的这套资源校验保留既定的大小写等价规则。这里约定的是受管资源布局，不能把同一条小写转换用于所有平台的路径。[PR #2471（MERGED）](https://github.com/oceanbase/powercontext/pull/2471#discussion_r4476825263)
- **路径的传输格式。** Git 给出正斜杠，Windows 的原生路径字符串常用反斜杠。比对目录身份时用本机路径语义。若写进未加引号的环境文件，反斜杠又可能被解析器吃掉，须按该文件格式序列化。验证要经过实际读取它的解析器。[PR #2875（MERGED）](https://github.com/oceanbase/powercontext/pull/2875#discussion_r4725021246) [PR #2304（MERGED）](https://github.com/oceanbase/powercontext/pull/2304#discussion_r4420977986)
- **用户可选的导入根。** 知识库导入一路读到文件时仍须处在允许的目录树内。历史复核同时覆盖目标目录与祖先目录变为符号链接，要求在读取界外字节前拒绝。这里判定的是访问权限，不宜借用工作区绑定为缺失路径保留的回退。[PR #2658（MERGED）](https://github.com/oceanbase/powercontext/pull/2658#discussion_r4587749611)

## 日志、公开回执和授权诊断各自保存什么

Gateway 的运行证据记录尝试、释放结果、耗时与已知用量，排除请求正文、提示词、输出、凭据和敏感路径。公开准备回执可以记录所选修订、遗漏原因和字节关联。没有回执时，保留原准备结果，也不能由此推断没有回退。[PR #2506（MERGED）](https://github.com/oceanbase/powercontext/pull/2506#pullrequestreview-5802353846) [PR #2258（MERGED）](https://github.com/oceanbase/powercontext/pull/2258) [网关证据字段](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/operate/gateway-evidence.md)

**运维需要逐条核对召回质量时，有一个明确例外。** Server 将同一次准备的原查询、候选阶段文本与最终正文写入专用诊断存储，按 Scope 权限和审计规则读取，写入失败不改准备结果。权限、存储位置和用途共同限定这项例外。固定基线默认采集，配置开关及保留上限仍见开放议题和 PR。原始 Source 归档也需保留精确内容。其中工作目录作为历史证据可被保留，其他记录的路径与凭据检查仍有效。[PR #2664（MERGED）](https://github.com/oceanbase/powercontext/pull/2664) [Issue #2689（OPEN）](https://github.com/oceanbase/powercontext/issues/2689) [PR #2940（OPEN）](https://github.com/oceanbase/powercontext/pull/2940#pullrequestreview-6143756687) [PR #2572（MERGED）](https://github.com/oceanbase/powercontext/pull/2572#pullrequestreview-5839708751)

## 插件配置和 Server 配置各有所有者

宿主插件负责连接地址、调用 Server 的凭据和本机绑定。MiniMax 的私有 MCP 项和插件提供的 MCP 项是两个独立连接。评审发现只更新前者会留下旧地址或认证信息。验证应实际选择被配置的那条连接。Server 则持有模型配置和后端，Server 插件经 `ctx.models` 使用已配置的模型、经 `ctx.storage` 访问自己的存储。知识库的分块策略按 Scope 键存在插件自己的存储里。创建 Scope 成功后，插件设置写失败，可以同一幂等键取回原 Scope 再补写。[PR #2205（MERGED）](https://github.com/oceanbase/powercontext/pull/2205#discussion_r4360397867) [PR #2205（MERGED）](https://github.com/oceanbase/powercontext/pull/2205#discussion_r4426316167) [插件开发接口](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/develop/plugins.md) [插件业务配置的归属](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/rfcs/2579-plugin-reload-and-apis.md)

同一份验收也可能运行两个模型服务。ZCode 活体验收分别输入宿主模型配置和 Server 生成配置，分别记录真正被选中的模型与服务行为。宿主能产生回复只验证了前一条链，自动抽取还要找到引用已采集 Source 的新记忆。[宿主与 Server 的验收配置](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/integrations/zcode/acceptance/README.md)

## 让生成物检查能证明它确实比过

修改公开 HTTP 契约后，在与主干合并的结果上重新生成客户端和已登记的消费端，再做契约测试。Handoff 新字段开发期间主干新增了 Dify 生成器，作者需要把这个消费端补进同一次生成。复制安装的宿主 helper 同理，改可编辑源，重生已提交副本，再查漂移。[PR #1783（MERGED）](https://github.com/oceanbase/powercontext/pull/1783#issuecomment-6097416130) [PR #2875（MERGED）](https://github.com/oceanbase/powercontext/pull/2875#discussion_r4725303856) [主干生成约定](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/AGENTS.md)

迁移资源还有一道历史检查。省略 `--base-ref` 表示只做结构自检。**显式给空字符串或纯空白**必须失败。CI 声称检查冻结历史时，要解析实际基线、比对成功后打印提交标识。PR 曾因把空值当成未指定而在完全没比过历史时返回成功。验收应覆盖省略、显式空值、真实基线以及篡改冻结资源四种输入。[PR #2713（MERGED）](https://github.com/oceanbase/powercontext/pull/2713#discussion_r4613955724) [PR #2713（MERGED）](https://github.com/oceanbase/powercontext/pull/2713#discussion_r4624292819) [基线检查实现](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/scripts/schema_release.py)
