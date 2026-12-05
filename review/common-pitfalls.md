# 分模块踩坑清单

先选本次改动会影响的动作，再用同一输入到实际调用处复核。链接的状态属于整单，反例属于所引评审轮次。

## 写入与恢复

### Memory 与 Source 的旧证据

旧 Source 能被新模型解码，新增字段的默认值却改变了摘要输入。新记忆能发布，稍后检查证据和重建投影均失败。远端序列化别名还可能与注册清单不一致。

从保留的原始材料复算摘要，覆盖旧修订、注册新版 Definition 后的重建，以及远端提交后读回。[PR #2004（MERGED）][pr-2004-d4279839051] [PR #2004（MERGED）][pr-2004-d4281905769] [PR #2004（MERGED）][pr-2004-r5580958792]

### 数据库迁移后的正常写入

计划允许已有扩展列，实际执行时冻结桥接所用的暂存表缺少该列。干净安装和只跑 `plan` 均看不到。

在已有 1.4.0 结构中保留普通列、生成列和扩展索引，分别验迁移后数据、排序和更新时重算。真实包升级还要按后端核验。[PR #2394（MERGED）][pr-2394-d4439739291] [PR #2394（MERGED）][pr-2394-d4440052715] [PR #2168（MERGED）][pr-2168-r5641652176]

SQLite 历史扩展列声明了 DEFAULT，应用省略该列时仍可能写入失败。按正常业务路径，在同一连接、同一事务连续写两个 Scope，再重开数据库读回。依赖上一次插入状态的必填默认表达式应在准入前拒绝，支持的默认值须通过两次写入。[PR #2394（MERGED） · 单次求值的盲区][pr-2394-r5736037513] [PR #2394（MERGED） · 修后复核][pr-2394-r5736577159] [两个 Scope 的测试][src-test-historical-server-migrations-l620]

### 限量后还有哪些项

[限量的对照样本](../decisions/preferences-and-biases.md#七限量前先确定承诺保留的集合)分别检验第 101 条可修订记忆、同名文档分页后的身份和顺序。

## 边界与授权

### Gateway 的实际字节

两边都把请求解析成 JSON 再比，测试会吃掉原始字节差异。评审在本地对照中让 Core 检查 128 字节、上游收到 129 字节，原断言仍绿。

比对上游收到的原始字节与获准载荷，再用解析后的结构检查注入位置。另查每次实际发送和响应释放所用绑定、截止时间。[PR #2861（MERGED）][pr-2861-d4717406427] [PR #2307（MERGED）][pr-2307-d4422107624]

### Python、HTTP 与 MCP 的公开入口

内部枚举漏从 Python 包导出，公开导入和测试收集均失败。DSH 也曾把前置条件失败显示成掉线。

从公开包导入，再经 HTTP/MCP 核对成功数据、业务错误及恢复动作。宿主注解不能授予权限。 [PR #1949（MERGED）][pr-1949-d4284741962] [PR #1883（MERGED）][pr-1883-d4216322195] [PR #2041（MERGED）][pr-2041]

### 宿主能力与插件重载

列表检查要覆盖当前目标的真实工具和公开操作。分支补入 `get_artifact_processing_status` 的绑定。临时移除这项后，显式传 Scope 的两例仍绿，省略 Scope 的两个入口均失败。

从 current/selection 操作及运行时 MCP 注册取样，经直接和懒加载入口传错或省略 Scope，查最终绑定和审批决定。插件重载另让旧请求跨过换版，核对原文件版本。 [PR #2876（OPEN） · 12-05 增量][v3-pr-2876] [省略与显式传入][v3-test-antigravity-hooks-py-l1122-l1155] [运行时工具表][v3-test-antigravity-hooks-py-l1188-l1205] [PR #1691（CLOSED，未合入）][pr-1691-d4089208697] [PR #2638（MERGED）][pr-2638-d4579642799]

### Desktop 打包、平台路径与撤权

小资源清单可以打包，全量展开成环境变量却使真正的 Tauri CLI 无法继续。Git 路径分隔符与 Windows 原生表示也会让测试把同一目录判成两个。

让固定版本打包工具实际消费全尺寸清单，标明到达的构建步骤。路径比较需按本机语义，再看原生 Windows 执行中哪些 POSIX 用例跳过。[PR #2503（MERGED）][pr-2503-d4489771566] [PR #2875（MERGED）][pr-2875-d4725303856]

已有授权时搜索私有正文，让结果进入视图缓存。撤销 Scope 访问权或让服务身份失效，再清空搜索框。先前的私有正文也应从视图消失。原评审记录了这条回归及其修订后的复核。[Desktop 的实际入口](../decisions/007-desktop-ops.md) [PR #2730（MERGED） · 旧结果回流][pr-2730-d4713493922] [PR #2730（MERGED） · 修订后的复核][pr-2730-r6114945011]

### Dashboard 转发参数

Dashboard 转发层把重复参数压成单值，直连 Artifact 接口只返回同时带两个标签的对象，页面却多返回一条。直接接口和页面使用相同数据、相同参数，比较两组对象身份，能把问题定位到转发层。单独测试页面能显示列表会放过它。[PR #2660（MERGED）][pr-2660-d4579289489] [PR #2660（MERGED）][pr-2660-d4579329075]

## 评测

### 测试与夹具

真实 Codex 首轮可能早于工具发现。另有用例只断言 409，命中错误的冲突原因也能通过。

确认工具就绪后实际批准、写入并读回。冲突同时核对业务码。[宿主实测范围](../practices/testing-and-verification.md#假宿主会漏掉什么真实宿主又证明了什么)注明固定模型。 [PR #2624（MERGED）][pr-2624-d4561526111] [PR #2624（MERGED）][pr-2624-r5900491544] [PR #2787（MERGED）][pr-2787-d4682935297]

### 知识库解析的分块位置

固定相同原始字节与格式，改变 parser profile，核对解析结果 ID 随之改变。只改切块或 embedding 设置时，可复用同一解析结果。再用独立标注做对照，把正确的词移到相邻块，保留整篇文字，逐块核对文本、顺序和位置。原评分器漏过错位，修订版给该样本 0.812 并拒绝。[解析身份][src-parser-contract-l287] [PR #2880（MERGED） · 错位反例][pr-2880-d4733709490] [PR #2880（MERGED） · 修订后的评分][pr-2880-r6131778306]

已合入的基础案例覆盖 Markdown 和独立图片。标注基线与检索阈值各自验收，跟踪议题仍开放。[Issue #2849（OPEN） · 期望样本的独立来源][is-2849-c7213325779]

评测成本另从每次尝试核对。[失败回合用量账](../practices/testing-and-verification.md#失败回合的-token-怎么记) 判断反例是否足以要求修改，见[阻塞与非阻塞的分界](blocking-vs-nonblocking.md)。

[pr-2004-d4279839051]: https://github.com/oceanbase/powercontext/pull/2004#discussion_r4279839051
[pr-2004-d4281905769]: https://github.com/oceanbase/powercontext/pull/2004#discussion_r4281905769
[pr-2004-r5580958792]: https://github.com/oceanbase/powercontext/pull/2004#pullrequestreview-5580958792
[pr-2394-d4439739291]: https://github.com/oceanbase/powercontext/pull/2394#discussion_r4439739291
[pr-2394-d4440052715]: https://github.com/oceanbase/powercontext/pull/2394#discussion_r4440052715
[pr-2168-r5641652176]: https://github.com/oceanbase/powercontext/pull/2168#pullrequestreview-5641652176
[pr-2394-r5736037513]: https://github.com/oceanbase/powercontext/pull/2394#pullrequestreview-5736037513
[pr-2394-r5736577159]: https://github.com/oceanbase/powercontext/pull/2394#pullrequestreview-5736577159
[src-test-historical-server-migrations-l620]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/tests/builtin/persistence/test_historical_server_migrations.py#L620-L683
[pr-2861-d4717406427]: https://github.com/oceanbase/powercontext/pull/2861#discussion_r4717406427
[pr-2307-d4422107624]: https://github.com/oceanbase/powercontext/pull/2307#discussion_r4422107624
[pr-1949-d4284741962]: https://github.com/oceanbase/powercontext/pull/1949#discussion_r4284741962
[pr-1883-d4216322195]: https://github.com/oceanbase/powercontext/pull/1883#discussion_r4216322195
[pr-2041]: https://github.com/oceanbase/powercontext/pull/2041
[pr-1691-d4089208697]: https://github.com/oceanbase/powercontext/pull/1691#discussion_r4089208697
[pr-2638-d4579642799]: https://github.com/oceanbase/powercontext/pull/2638#discussion_r4579642799
[pr-2503-d4489771566]: https://github.com/oceanbase/powercontext/pull/2503#discussion_r4489771566
[pr-2875-d4725303856]: https://github.com/oceanbase/powercontext/pull/2875#discussion_r4725303856
[pr-2730-d4713493922]: https://github.com/oceanbase/powercontext/pull/2730#discussion_r4713493922
[pr-2730-r6114945011]: https://github.com/oceanbase/powercontext/pull/2730#pullrequestreview-6114945011
[pr-2660-d4579289489]: https://github.com/oceanbase/powercontext/pull/2660#discussion_r4579289489
[pr-2660-d4579329075]: https://github.com/oceanbase/powercontext/pull/2660#discussion_r4579329075
[pr-2624-d4561526111]: https://github.com/oceanbase/powercontext/pull/2624#discussion_r4561526111
[pr-2624-r5900491544]: https://github.com/oceanbase/powercontext/pull/2624#pullrequestreview-5900491544
[pr-2787-d4682935297]: https://github.com/oceanbase/powercontext/pull/2787#discussion_r4682935297
[src-parser-contract-l287]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/plugins/knowledge-base/pc_knowledge_base/parser_contract.py#L287-L307
[pr-2880-d4733709490]: https://github.com/oceanbase/powercontext/pull/2880#discussion_r4733709490
[pr-2880-r6131778306]: https://github.com/oceanbase/powercontext/pull/2880#pullrequestreview-6131778306
[is-2849-c7213325779]: https://github.com/oceanbase/powercontext/issues/2849#issuecomment-7213325779
[v3-pr-2876]: https://github.com/oceanbase/powercontext/pull/2876
[v3-test-antigravity-hooks-py-l1122-l1155]: https://github.com/oceanbase/powercontext/blob/489ca7d095dce4529f2925b7891229cb516f07a9/tests/antigravity_plugin/test_antigravity_hooks.py#L1122-L1155
[v3-test-antigravity-hooks-py-l1188-l1205]: https://github.com/oceanbase/powercontext/blob/489ca7d095dce4529f2925b7891229cb516f07a9/tests/antigravity_plugin/test_antigravity_hooks.py#L1188-L1205
