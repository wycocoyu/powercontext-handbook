# 测试分层与实证尺度

## 从承诺倒推要跑到哪一层

| 要在说明中声称的结果 | 历史评审接受的观察位置 |
| --- | --- |
| 执行器能处理超时、取消或未知结果 | 用确定性故障输入核对状态，再经真实进程或套接字核对是否实际发送、是否交付字节。脚本控制的上游不能说明供应方计费或生成质量。[PR #2307（MERGED） · 执行器实测][pr-2307-r5710255070] [PR #2307（MERGED） · 组合进程验证][pr-2307-r5710416578] |
| 某宿主的插件能完成授权、绑定、写入、搜索 | 经宿主真实安装、信任、工具发现与调用路径，在 Server 和持久化一侧观察结果，同时说明用的是真实模型还是固定响应。[PR #2624（MERGED） · 真实宿主复核][pr-2624-r5900491544-q1] |
| 某已发布版本能升级 | 由旧 wheel 的 HTTP Server 写出有业务数据的库，用候选 wheel 升级，重启后读旧数据、写新数据、复用引用，再测重复执行或中断恢复。[PR #2168（MERGED） · 已发布安装包升级矩阵][pr-2168-r5641652176] |
| 某平台能按工作区找回 Scope | 在对应操作系统制造指向同一目录的真实别名，观察绑定、查找、解除绑定是否落到同一 Scope。[PR #2043（MERGED） · Windows 别名复核][pr-2043-d4307699280] |

## 假宿主会漏掉什么，真实宿主又证明了什么

**夹具跳过了哪一步？** 直接向钩子脚本喂入事件，可以验证参数，却跳过宿主信任与 MCP 工具发现。后来用隔离主目录安装插件，让 `codex exec` 连接启用 Bearer 认证的 Server 和 SQLite。首轮评审发现第一次模型请求早于工具就绪，连审批拒绝的断言都没走到。[PR #2624（MERGED） · 工具发现时序][pr-2624-r5888561358]

**什么算跑通？** 恢复授权后要实际写入并搜到记忆。早期版本走到搜索仍可能收到 422。修订后的 Linux、Codex 0.167.2、Python 3.12 组合才完成这条路径。模型使用固定响应，这次实测覆盖了真实宿主的授权与调用时序。[PR #2624（MERGED） · 复核环境和范围][pr-2624-r5900491544]

Gateway 评审同样分层。hidb4ai 先用实际二进制、本地 HTTP 和脚本故障核对重复发送等问题。待 Core 拆分实现可用，又把真实 Core、Gateway、SQLite 和本地上游连起来，验证认证、注入与采集。评审特意保留了未覆盖项，包括真实供应方质量、计费和后台抽取。若结论涉及真实供应方，就要记录实际目标、模式、请求路径和观察结果。未合入的加密项方案即便有真实 API 试验，也不能据此声明产品支持该模式。[PR #2307（MERGED） · 组合进程验证][pr-2307-r5710416578] [PR #2429（CLOSED，未合入） · 关闭未合入的决定][pr-2429-c6910396020]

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

Rust 词法分析试点先核对输出顺序、重复项和编码一致，再预热同一语料、交替两端顺序，取九轮中位数。作者对一次指定提交的报告列出 12 篇中文文档共 101,036 字符，Python 为 133.866 毫秒，Rust 为 15.118 毫秒。同一短查询连续执行 1,000 次是另一项负载。计时含 Python 与 Rust 间的转换，未计读盘、HTTP、数据库和召回。作者原话是“不能据此声称整个 PowerContext 请求快 8.85 倍”。该 PR 后来把目标扩到默认入口，快照时仍开放。早期试点的结果不能替代新安装物和整条请求路径的验证。[PR #2735（OPEN） · 原始性能测量][pr-2735-c7038844602] [PR #2735（OPEN）][pr-2735]

规模实测还要区分风险和已发生的违约。一次 Source 提案中，PsiACE 观察到已有 5,000 条记录时，追加一条会删除 5,000 行、插入 5,001 行。他建议增量维护，或者按预期规模说明全量替换的代价，并明确标作非阻塞，因为当时没有错误结果或违反延迟预算的证据。该 PR 关闭未合入。另一份诊断清理方案则在评审中既有查询计划也有行为反例。前者显示分批清理仍反复排序，后者通过真实 SQLite 证实它会删除在既定保留策略下应留下的记录。[PR #1717（CLOSED，未合入） · 写放大与延迟证据][pr-1717-d4078336625] [PR #2940（OPEN） · 清理查询计划][pr-2940-d4750728481] [PR #2940（OPEN） · 保留策略反例][pr-2940-r6143756687]

## 原生平台和 CI 结果要读到最后一个动作

Kimi Code 把路径当作工作区绑定键。Windows 上，目录联接和同一路径的大小写变体曾使调用落回默认 Scope。修复后的本机 Node 用例验证了三个入口能找回同一绑定。在 POSIX 上，先折叠 `..` 再跟随符号链接，会得到不同目录。评审用 WSL Ubuntu 的真实链接单独复现，随后复核直接解析原始路径的修订。一个操作系统上的通过不能推翻另一个上的反例。[PR #2043（MERGED） · 错误工作区绑定][pr-2043-d4306010304] [PR #2043（MERGED） · Windows 别名复核][pr-2043-d4307699280] [PR #2043（MERGED） · POSIX 路径反例][pr-2043-d4309881503] [PR #2043（MERGED） · 修正路径顺序][pr-2043-d4311053988]

CI 超时也要写清停在哪里。Gateway 一次评审看到 53 个真实监听器用例全部通过，作业却在清理步骤撞到 20 分钟上限。另一例的升级任务执行后上传证据连接重置，矩阵缺少结果。前者足以报告监听器用例执行成功，后者不足以签署最终发行包升级验收。两者都不能仅凭红色状态推断产品回归，也不能因 PR 后来合入就补记为绿。[PR #2630（MERGED） · 作业清理阶段超时][pr-2630-c6998616377] [PR #2713（MERGED） · 合入后验收缺口][pr-2713-c7156169636]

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
