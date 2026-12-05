# 测试分层与实证尺度

## 从承诺倒推要跑到哪一层

| 要在说明中声称的结果 | 历史评审接受的观察位置 |
| --- | --- |
| 执行器能处理超时、取消或未知结果 | 用确定性故障输入核对状态，再经真实进程或套接字核对是否实际发送、是否交付字节。脚本控制的上游不能说明供应方计费或生成质量。[PR #2307（MERGED） · 执行器实测][pr-2307-r5710255070] [PR #2307（MERGED） · 组合进程验证][pr-2307-r5710416578] |
| 某宿主的插件能完成授权、绑定、写入、搜索 | 经宿主真实安装、信任、工具发现与调用路径，在 Server 和持久化一侧观察结果，同时说明用的是真实模型还是固定响应。[PR #2624（MERGED） · 真实宿主复核][pr-2624-r5900491544-q1] |
| 某已发布版本能升级 | 由旧 wheel 的 HTTP Server 写出有业务数据的库，用候选 wheel 升级，重启后读旧数据、写新数据、复用引用，再测重复执行或中断恢复。[PR #2168（MERGED） · 已发布安装包升级矩阵][pr-2168-r5641652176] |
| 某平台能按工作区找回 Scope | 在对应操作系统制造指向同一目录的真实别名，观察绑定、查找、解除绑定是否落到同一 Scope。[PR #2043（MERGED） · Windows 别名复核][pr-2043-d4307699280] |

## 假宿主会漏掉什么，真实宿主又证明了什么

Hook 事件夹具跳过信任和工具发现。隔离安装后用 codex exec 连 Bearer Server 与 SQLite，才看到首次模型请求早于工具就绪，测试在批准前就退出。 [PR #2624（MERGED） · 工具发现时序][pr-2624-r5888561358]

恢复授权后实际写入并搜到记忆。早期仍可收到 422。复核通过的组合是 Linux、Codex 0.167.2、Python 3.12，使用固定模型响应。 [PR #2624（MERGED） · 复核环境和范围][pr-2624-r5900491544]

Gateway 先用真实二进制与脚本故障查重发，再连 Core、SQLite、本地上游查认证、注入与采集。供应方质量、计费和后台抽取另验。未合入的加密项方案只代表当次指定目标的 API 试验。 [PR #2307（MERGED） · 组合进程验证][pr-2307-r5710416578] [PR #2429（CLOSED，未合入） · 关闭未合入的决定][pr-2429-c6910396020]

**重复回合。** 分支用已安装 Hook、Uvicorn 和 SQLite 重放 (A, A, B, A)，每轮另送一次工具循环。按 Scope、日志位置读回恰好四条且 turn ID 互异。另一用例从安装生成的 MCP 配置实际调用，核对 Scope 改写、ask 和 Handoff 回读。模型受控。Desktop 2.38.0、agy CLI 1.5.25 是录制载荷的版本，重放不能替代活宿主验收。 [PR #2876（OPEN） · 12-05 增量][v3-pr-2876] [循环与数据库断言][v3-test-antigravity-service-chain-py-l240-l279] [实际 MCP 入口和结果][v3-test-antigravity-service-chain-py-l380-l402] [两端载荷版本][v3-recorded-antigravity-payloads-json-l2-l5]

## 数据库用旧包制造历史，用断点验证恢复

一次升级评审分别安装正式的 1.3.0 和 1.4.0，经各自 HTTP Server 写库，再运行候选 wheel。相同的目标软件，在 1.3.0 的 SQLite 和 OceanBase 走通，seekDB 的业务检查走通但暴露错误分类问题。1.4.0 在这三个后端都报 `unknown_baseline`。评审还回旧版本读取被拒绝的库，核对失败没有改数据。报告写明使用了真实生成与向量服务、关闭 Code、向量为 1024 维，并列出小样本无法证明的生产规模和远端备份恢复。这些是被打回的那个提交的结果，主干后续分别登记了两种发布来源。[PR #2168（MERGED） · 已发布安装包升级矩阵][pr-2168-r5641652176] [主干的已登记升级路径][src-database-migrations]

另一个 seekDB 例子里，测试若一直持有引擎租约，就跳过了最后一个客户端关闭后的真实重启。回归用例移除保活租约，在事务已提交、日志未前进的断点中断，再查询真实中间修订，最后核对原内容和标签。结束版本号正确只能回答走到了哪儿，这个中间断言才能回答经过了哪条恢复路径。[PR #2328（MERGED）][pr-2328]

## Topic Memory 向量重建要由新进程接手

这是更换 embedding profile 的开放设计验收样例。SQLite 受审提交 `98287a4d` 曾在 apply 成功后无法重启。OceanBase 的 `9275f2cc` 在改维失败时已失去旧索引，同维切换成功也可能留下一份过时的维护日志。[Issue #2612（OPEN）][is-2612] [PR #2615（OPEN） · SQLite 重启][pr-2615-r5888458162] [PR #2615（OPEN） · OceanBase 索引与日志][pr-2615-r5922664851]

1. 对有可召回记忆的库做只读预演。核对数据库和日志没有写入，模型客户端也没有创建。
2. 在暂存新向量时中断。用旧配置查询，核对仍能读原修订并召回原对象。
3. 退出原进程。新维护进程只凭持久记录续跑。若后端不支持该转换，应在改动旧索引前拒绝，旧库仍可打开。
4. 完成切换后重启真实 Server。按旧引用读原修订，用新 profile 召回同一对象，再核对物理索引、配置与迁移日志一致。

重建 PR 在 `82b5ea07` 仍开放。此时主干已撤回合并记忆的历史别名召回，并保留已发布迁移资源。旧一轮对别名向量的要求只适用于那个受审分支。上述步骤供审查新方案，固定版本没有据此交付生产重建命令。[PR #2615（OPEN） · 复审时目标已变][pr-2615-r6143663543] [PR #2935（MERGED） · 撤回后的范围][pr-2935-r6124680445]

## 失败回合的 token 怎么记

WorkBuddy 评审原案中，本地模型每次返回 101 个输入、7 个输出 token，候选却引用了无效证据 ID。四次尝试都标为失败，旧报告把四份已知用量都丢了。固定版从已完成和生成失败的行取已知用量，有缺失时另标总量不完整。[PR #2122（MERGED） · 失败行复现][pr-2122-d4358140119] [已知量与完整量][src-report-l323]

下面三行是复算示例。可评分数按有有效候选的行计，token 按供应方实际给出的数计。

| 尝试 | 可评分 | 输入 token | 输出 token |
| --- | ---: | ---: | ---: |
| 生成成功且候选有效 | 1 | 80 | 6 |
| 有响应，证据校验失败 | 0 | 101 | 7 |
| 调用失败，供应方未给用量 | 0 | unknown | unknown |

共 3 次尝试，1 次可评分。已知输入 181、输出 13，另有 1 次用量缺失，所以整组总用量未知。重放时另存完整原始捕获，给本轮输入标明发言归属，按完整事实匹配证据。“37 天”和“370 天”不能因检索到同一段文字就计作同一事实。冻结实验版本与输入，才有可比的污染率。生产投影仍有开放议题。[PR #2122（MERGED） · 污染探针反例][pr-2122-d4358140107] [PR #2122（MERGED） · 冻结报告的范围][pr-2122-r5628821810] [Issue #2119（OPEN）][is-2119]

恢复评测要按案例对照实际 MCP 调用和允许的重试次数。Experience 自动评分则要固定运行身份，把生成失败留在总尝试分母内，并隔离出可评分样本。脚本案例的复核没有重跑历史私有模型会话。[PR #2146（MERGED） · 九个脚本案例与范围][pr-2146-r5692126099] [PR #2315（MERGED） · 运行身份与失败隔离][pr-2315-r5710273825]

## 延迟指标必须有分母

冻结语料、核对顺序重复与编码，预热后交替执行取九轮中位数。Rust 试点中 12 篇中文文档共 101,036 字符，Python 133.866 毫秒、Rust 15.118 毫秒。计时含两端转换，未含读盘、HTTP、数据库及召回。短查询连跑 1,000 次是另一负载。快照时 PR 已扩大目标仍开放，这组数只适用于试点。 [PR #2735（OPEN） · 原始性能测量][pr-2735-c7038844602] [PR #2735（OPEN）][pr-2735]

一次追加出现删 5,000 行、插 5,001 行，缺少结果或延迟违约证据，见[非阻塞判据](../review/blocking-vs-nonblocking.md#可以记录风险并继续的情形)。另一份诊断清理评审既看到反复排序，也在 SQLite 复现删掉应保留的行，后者可独立要求修改。 [PR #1717（CLOSED，未合入） · 写放大与延迟证据][pr-1717-d4078336625] [PR #2940（OPEN） · 清理查询计划][pr-2940-d4750728481] [PR #2940（OPEN） · 保留策略反例][pr-2940-r6143756687]

## 原生平台和 CI 结果要读到最后一个动作

Kimi Code 把路径当作工作区绑定键。Windows 上，目录联接和同一路径的大小写变体曾使调用落回默认 Scope。修复后的本机 Node 用例验证了三个入口能找回同一绑定。在 POSIX 上，先折叠 `..` 再跟随符号链接，会得到不同目录。评审用 WSL Ubuntu 的真实链接单独复现，随后复核直接解析原始路径的修订。一个操作系统上的通过不能推翻另一个上的反例。[PR #2043（MERGED） · 错误工作区绑定][pr-2043-d4306010304] [PR #2043（MERGED） · Windows 别名复核][pr-2043-d4307699280] [PR #2043（MERGED） · POSIX 路径反例][pr-2043-d4309881503] [PR #2043（MERGED） · 修正路径顺序][pr-2043-d4311053988]

Gateway 的 53 个监听器用例已过，作业在清理时撞 20 分钟上限。另一次升级的证据上传连接重置，矩阵缺格。报告各自到达的动作，发行包验收须等矩阵证据齐全。 [PR #2630（MERGED） · 作业清理阶段超时][pr-2630-c6998616377] [PR #2713（MERGED） · 合入后验收缺口][pr-2713-c7156169636]

[pr-2307-r5710255070]: https://github.com/oceanbase/powercontext/pull/2307#pullrequestreview-5710255070 "hidb4ai · They do not establish real-provider or real-Core acceptance."
[pr-2307-r5710416578]: https://github.com/oceanbase/powercontext/pull/2307#pullrequestreview-5710416578
[pr-2624-r5900491544-q1]: https://github.com/oceanbase/powercontext/pull/2624#pullrequestreview-5900491544 "hidb4ai · The real Codex flow now completes approval, session-scope binding, Memory writes and search on Linux"
[pr-2168-r5641652176]: https://github.com/oceanbase/powercontext/pull/2168#pullrequestreview-5641652176
[pr-2043-d4307699280]: https://github.com/oceanbase/powercontext/pull/2043#discussion_r4307699280
[pr-2624-r5888561358]: https://github.com/oceanbase/powercontext/pull/2624#pullrequestreview-5888561358
[pr-2624-r5900491544]: https://github.com/oceanbase/powercontext/pull/2624#pullrequestreview-5900491544
[pr-2429-c6910396020]: https://github.com/oceanbase/powercontext/pull/2429#issuecomment-6910396020 "frf12 · we will defer support for running it with enforcing inference protection and close this PR without merging."
[src-database-migrations]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/operate/database-migrations.md
[pr-2328]: https://github.com/oceanbase/powercontext/pull/2328
[is-2612]: https://github.com/oceanbase/powercontext/issues/2612
[pr-2615-r5888458162]: https://github.com/oceanbase/powercontext/pull/2615#pullrequestreview-5888458162
[pr-2615-r5922664851]: https://github.com/oceanbase/powercontext/pull/2615#pullrequestreview-5922664851
[pr-2615-r6143663543]: https://github.com/oceanbase/powercontext/pull/2615#pullrequestreview-6143663543
[pr-2935-r6124680445]: https://github.com/oceanbase/powercontext/pull/2935#pullrequestreview-6124680445
[pr-2122-d4358140119]: https://github.com/oceanbase/powercontext/pull/2122#discussion_r4358140119
[src-report-l323]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/evaluation/memory/capture_ownership/src/powercontext_eval_capture_ownership/report.py#L323-L360
[pr-2122-d4358140107]: https://github.com/oceanbase/powercontext/pull/2122#discussion_r4358140107
[pr-2122-r5628821810]: https://github.com/oceanbase/powercontext/pull/2122#pullrequestreview-5628821810
[is-2119]: https://github.com/oceanbase/powercontext/issues/2119
[pr-2146-r5692126099]: https://github.com/oceanbase/powercontext/pull/2146#pullrequestreview-5692126099
[pr-2315-r5710273825]: https://github.com/oceanbase/powercontext/pull/2315#pullrequestreview-5710273825
[pr-2735-c7038844602]: https://github.com/oceanbase/powercontext/pull/2735#issuecomment-7038844602 "AlexStocks · 不能据此声称整个 PowerContext 请求快 8.85 倍"
[pr-2735]: https://github.com/oceanbase/powercontext/pull/2735
[pr-1717-d4078336625]: https://github.com/oceanbase/powercontext/pull/1717#discussion_r4078336625 "PsiACE · Consider incremental updates, or justify full replacement against the expected scale."
[pr-2940-d4750728481]: https://github.com/oceanbase/powercontext/pull/2940#discussion_r4750728481
[pr-2940-r6143756687]: https://github.com/oceanbase/powercontext/pull/2940#pullrequestreview-6143756687
[pr-2043-d4306010304]: https://github.com/oceanbase/powercontext/pull/2043#discussion_r4306010304
[pr-2043-d4309881503]: https://github.com/oceanbase/powercontext/pull/2043#discussion_r4309881503
[pr-2043-d4311053988]: https://github.com/oceanbase/powercontext/pull/2043#discussion_r4311053988
[pr-2630-c6998616377]: https://github.com/oceanbase/powercontext/pull/2630#issuecomment-6998616377
[pr-2713-c7156169636]: https://github.com/oceanbase/powercontext/pull/2713#issuecomment-7156169636
[v3-pr-2876]: https://github.com/oceanbase/powercontext/pull/2876
[v3-test-antigravity-service-chain-py-l240-l279]: https://github.com/oceanbase/powercontext/blob/489ca7d095dce4529f2925b7891229cb516f07a9/tests/e2e/test_antigravity_service_chain.py#L240-L279
[v3-test-antigravity-service-chain-py-l380-l402]: https://github.com/oceanbase/powercontext/blob/489ca7d095dce4529f2925b7891229cb516f07a9/tests/e2e/test_antigravity_service_chain.py#L380-L402
[v3-recorded-antigravity-payloads-json-l2-l5]: https://github.com/oceanbase/powercontext/blob/489ca7d095dce4529f2925b7891229cb516f07a9/tests/antigravity_plugin/fixtures/recorded_antigravity_payloads.json#L2-L5
