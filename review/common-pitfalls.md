# 分模块踩坑清单

从自己改动的模块进入，沿最后一列查到历史行内意见。每行都给出一个能区分正确实现与错误实现的观察点。标注的状态属于整单，具体问题出现在链接所指的版本。

| 模块 | 容易漏掉的行为 | 怎样复核，原线程看哪里 |
| --- | --- | --- |
| Rust Gateway | 两边都把请求解析成 JSON 再比，测试会吃掉原始字节差异。评审在本地对照中让 Core 检查 128 字节、上游收到 129 字节，原断言仍绿。 | 比对上游收到的原始字节与获准载荷，再用解析后的结构检查注入位置。另查每次实际发送和响应释放所用绑定、截止时间。[PR #2861（MERGED）](https://github.com/oceanbase/powercontext/pull/2861#discussion_r4717406427) [PR #2307（MERGED）](https://github.com/oceanbase/powercontext/pull/2307#discussion_r4422107624) |
| Memory / Source | 旧 Source 能被新模型解码，新增字段的默认值却改变了摘要输入。新记忆能发布，稍后检查证据和重建投影均失败。远端序列化别名还可能与注册清单不一致。 | 从保留的原始材料复算摘要，覆盖旧修订、注册新版 Definition 后的重建，以及远端提交后读回。[PR #2004（MERGED）](https://github.com/oceanbase/powercontext/pull/2004#discussion_r4279839051) [PR #2004（MERGED）](https://github.com/oceanbase/powercontext/pull/2004#discussion_r4281905769) [PR #2004（MERGED）](https://github.com/oceanbase/powercontext/pull/2004#pullrequestreview-5580958792) |
| 数据库迁移 | 计划允许已有扩展列，实际执行时冻结桥接所用的暂存表缺少该列。干净安装和只跑 `plan` 均看不到。 | 在已有 1.4.0 结构中保留普通列、生成列和扩展索引，分别验迁移后数据、排序和更新时重算。真实包升级还要按后端核验。[PR #2394（MERGED）](https://github.com/oceanbase/powercontext/pull/2394#discussion_r4439739291) [PR #2394（MERGED）](https://github.com/oceanbase/powercontext/pull/2394#discussion_r4440052715) [PR #2168（MERGED）](https://github.com/oceanbase/powercontext/pull/2168#pullrequestreview-5641652176) |
| Python / HTTP / MCP | 枚举在内部已定义，公开 Python 导入漏导出，调用方与整份 HTTP/SDK 测试在收集阶段就失败。宿主另一端还可能把可恢复的前置条件失败显示为服务不可用。 | 从公开包导入，再经 HTTP 或相应 MCP 工具到同一 Server。分别核对成功数据、错误码和调用方下一步。工具注解只向宿主描述副作用。[PR #1949（MERGED）](https://github.com/oceanbase/powercontext/pull/1949#discussion_r4284741962) [PR #1883（MERGED）](https://github.com/oceanbase/powercontext/pull/1883#discussion_r4216322195) [PR #2041（MERGED）](https://github.com/oceanbase/powercontext/pull/2041) |
| 宿主集成与插件 | 从全局操作表生成工具会使能力不同的宿主都展示同一组工具。另一个已合入案例中，更新磁盘目录后，在途的旧插件调用读到了新版本。 | 检查每个目标安装后的工具列表与能力表，再让旧请求跨过一次重载，核对它读到的文件版本。两项分别验证声明与执行。[PR #1691（CLOSED，未合入）](https://github.com/oceanbase/powercontext/pull/1691#discussion_r4089208697) [PR #2638（MERGED）](https://github.com/oceanbase/powercontext/pull/2638#discussion_r4579642799) |
| Desktop / 独立 Ops / 平台路径 | 小资源清单可以打包，全量展开成环境变量却使真正的 Tauri CLI 无法继续。Git 路径分隔符与 Windows 原生表示也会让测试把同一目录判成两个。 | 让固定版本打包工具实际消费全尺寸清单，标明到达的构建步骤。路径比较需按本机语义，再看原生 Windows 执行中哪些 POSIX 用例跳过。[PR #2503（MERGED）](https://github.com/oceanbase/powercontext/pull/2503#discussion_r4489771566) [PR #2875（MERGED）](https://github.com/oceanbase/powercontext/pull/2875#discussion_r4725303856) |
| 测试与夹具 | MCP 服务最后列出了工具，宿主的第一轮模型请求却早于工具发现。测试在批准动作前就退出。还有些断言只看 409，合法的另一种冲突也能让用例通过。 | 先确认宿主已发现目标工具，再观察实际批准、写入与读回。冲突分支同时断言业务错误码。真实 Codex 的这次验收使用夹具模型。[PR #2624（MERGED）](https://github.com/oceanbase/powercontext/pull/2624#discussion_r4561526111) [PR #2624（MERGED）](https://github.com/oceanbase/powercontext/pull/2624#pullrequestreview-5900491544) [PR #2787（MERGED）](https://github.com/oceanbase/powercontext/pull/2787#discussion_r4682935297) |

同一类问题常跨两个模块。比如 Dashboard 转发层把重复参数压成单值，直连 Artifact 接口只返回同时带两个标签的对象，页面却多返回一条。直接接口和页面使用相同数据、相同参数，比较两组对象身份，能把问题定位到转发层。单独测试页面能显示列表会放过它。[PR #2660（MERGED）](https://github.com/oceanbase/powercontext/pull/2660#discussion_r4579289489) [PR #2660（MERGED）](https://github.com/oceanbase/powercontext/pull/2660#discussion_r4579329075)

遇到表中情形后，可按[阻塞与非阻塞的分界](blocking-vs-nonblocking.md)判断由谁处理。需要安排验收时，参见[测试分层与实证尺度](../practices/testing-and-verification.md)。
