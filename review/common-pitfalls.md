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

默认 Atomic 对账把唯一可修订的事实放在第 101 位，再检查其身份进入比较。分页接口让两个集合各含一篇同名文档，比对所有分页和不分页的对象及顺序。[限量前先确定承诺保留的集合](../decisions/preferences-and-biases.md#七限量前先确定承诺保留的集合)

## 边界与授权

### Gateway 的实际字节

两边都把请求解析成 JSON 再比，测试会吃掉原始字节差异。评审在本地对照中让 Core 检查 128 字节、上游收到 129 字节，原断言仍绿。

比对上游收到的原始字节与获准载荷，再用解析后的结构检查注入位置。另查每次实际发送和响应释放所用绑定、截止时间。[PR #2861（MERGED）][pr-2861-d4717406427] [PR #2307（MERGED）][pr-2307-d4422107624]

### Python、HTTP 与 MCP 的公开入口

枚举在内部已定义，公开 Python 导入漏导出，调用方与整份 HTTP/SDK 测试在收集阶段就失败。宿主另一端还可能把可恢复的前置条件失败显示为服务不可用。

从公开包导入，再经 HTTP 或相应 MCP 工具到同一 Server。分别核对成功数据、错误码和调用方下一步。工具注解只向宿主描述副作用。[PR #1949（MERGED）][pr-1949-d4284741962] [PR #1883（MERGED）][pr-1883-d4216322195] [PR #2041（MERGED）][pr-2041]

### 宿主能力与插件重载

从全局操作表生成工具会使能力不同的宿主都展示同一组工具。另一个已合入案例中，更新磁盘目录后，在途的旧插件调用读到了新版本。

检查每个目标安装后的工具列表与能力表，再让旧请求跨过一次重载，核对它读到的文件版本。两项分别验证声明与执行。[PR #1691（CLOSED，未合入）][pr-1691-d4089208697] [PR #2638（MERGED）][pr-2638-d4579642799]

### Desktop 打包、平台路径与撤权

小资源清单可以打包，全量展开成环境变量却使真正的 Tauri CLI 无法继续。Git 路径分隔符与 Windows 原生表示也会让测试把同一目录判成两个。

让固定版本打包工具实际消费全尺寸清单，标明到达的构建步骤。路径比较需按本机语义，再看原生 Windows 执行中哪些 POSIX 用例跳过。[PR #2503（MERGED）][pr-2503-d4489771566] [PR #2875（MERGED）][pr-2875-d4725303856]

已有授权时搜索私有正文，让结果进入视图缓存。撤销 Scope 访问权或让服务身份失效，再清空搜索框。先前的私有正文也应从视图消失。原评审记录了这条回归及其修订后的复核。[Desktop 的实际入口](../decisions/007-desktop-ops.md) [PR #2730（MERGED） · 旧结果回流][pr-2730-d4713493922] [PR #2730（MERGED） · 修订后的复核][pr-2730-r6114945011]

### Dashboard 转发参数

Dashboard 转发层把重复参数压成单值，直连 Artifact 接口只返回同时带两个标签的对象，页面却多返回一条。直接接口和页面使用相同数据、相同参数，比较两组对象身份，能把问题定位到转发层。单独测试页面能显示列表会放过它。[PR #2660（MERGED）][pr-2660-d4579289489] [PR #2660（MERGED）][pr-2660-d4579329075]

## 评测

### 测试与夹具

MCP 服务最后列出了工具，宿主的第一轮模型请求却早于工具发现。测试在批准动作前就退出。还有些断言只看 409，合法的另一种冲突也能让用例通过。

先确认宿主已发现目标工具，再观察实际批准、写入与读回。冲突分支同时断言业务错误码。真实 Codex 的这次验收使用夹具模型。[PR #2624（MERGED）][pr-2624-d4561526111] [PR #2624（MERGED）][pr-2624-r5900491544] [PR #2787（MERGED）][pr-2787-d4682935297]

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
