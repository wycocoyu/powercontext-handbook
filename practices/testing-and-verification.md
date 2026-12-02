# 测试分层与实证尺度

## 从承诺倒推要跑到哪一层

| 要在说明中声称的结果 | 历史评审接受的观察位置 |
| --- | --- |
| 执行器能处理超时、取消或未知结果 | 用确定性故障输入核对状态，再经真实进程或套接字核对是否实际发送、是否交付字节。脚本控制的上游不能说明供应方计费或生成质量。[PR #2307（MERGED） · 执行器实测](https://github.com/oceanbase/powercontext/pull/2307#pullrequestreview-5710255070 "hidb4ai · They do not establish real-provider or real-Core acceptance.") [PR #2307（MERGED） · 组合进程验证](https://github.com/oceanbase/powercontext/pull/2307#pullrequestreview-5710416578) |
| 某宿主的插件能完成授权、绑定、写入、搜索 | 经宿主真实安装、信任、工具发现与调用路径，在 Server 和持久化一侧观察结果，同时说明用的是真实模型还是固定响应。[PR #2624（MERGED） · 真实宿主复核](https://github.com/oceanbase/powercontext/pull/2624#pullrequestreview-5900491544 "hidb4ai · The real Codex flow now completes approval, session-scope binding, Memory writes and search on Linux") |
| 某已发布版本能升级 | 由旧 wheel 的 HTTP Server 写出有业务数据的库，用候选 wheel 升级，重启后读旧数据、写新数据、复用引用，再测重复执行或中断恢复。[PR #2168（MERGED） · 已发布安装包升级矩阵](https://github.com/oceanbase/powercontext/pull/2168#pullrequestreview-5641652176) |
| 某平台能按工作区找回 Scope | 在对应操作系统制造指向同一目录的真实别名，观察绑定、查找、解除绑定是否落到同一 Scope。[PR #2043（MERGED） · Windows 别名复核](https://github.com/oceanbase/powercontext/pull/2043#discussion_r4307699280) |

## 假宿主会漏掉什么，真实宿主又证明了什么

早期 Codex 用例直接向钩子脚本投喂构造的事件。它可以固定参数处理，却跳过宿主何时发事件、何时信任钩子、何时完成 MCP 工具发现。新用例用隔离的主目录实际安装插件，由 `codex exec` 连接启用 Bearer 认证的 Server 和 SQLite。首轮评审即发现工具发现与第一次模型请求有时序竞争，连“审批拒绝”的断言都没走到。即使走过去，恢复后的搜索仍可能收到 422。hidb4ai 要求修改，后在 Linux、Codex 0.167.2、Python 3.12 的组合下复核到搜索完成，才批准。模型仍由固定响应驱动，因此能够重现授权时序，也明确限定了验证范围。[PR #2624（MERGED）](https://github.com/oceanbase/powercontext/pull/2624) [PR #2624（MERGED） · 工具发现时序](https://github.com/oceanbase/powercontext/pull/2624#pullrequestreview-5888561358) [PR #2624（MERGED） · 真实宿主复核](https://github.com/oceanbase/powercontext/pull/2624#pullrequestreview-5900491544 "hidb4ai · The real Codex flow now completes approval, session-scope binding, Memory writes and search on Linux")

Gateway 评审同样分层。hidb4ai 先用实际二进制、本地 HTTP 和脚本故障核对重复发送等问题。待 Core 拆分实现可用，又把真实 Core、Gateway、SQLite 和本地上游连起来，验证认证、注入与采集。评审特意保留了未覆盖项，包括真实供应方质量、计费和后台抽取。若结论涉及真实供应方，就要记录实际目标、模式、请求路径和观察结果。未合入的加密项方案即便有真实 API 试验，也不能据此声明产品支持该模式。[PR #2307（MERGED） · 组合进程验证](https://github.com/oceanbase/powercontext/pull/2307#pullrequestreview-5710416578) [PR #2429（CLOSED，未合入） · 关闭未合入的决定](https://github.com/oceanbase/powercontext/pull/2429#issuecomment-6910396020 "frf12 · we will defer support for running it with enforcing inference protection and close this PR without merging.")

## 数据库用旧包制造历史，用断点验证恢复

一次升级评审分别安装正式的 1.3.0 和 1.4.0，经各自 HTTP Server 写库，再运行候选 wheel。相同的目标软件，在 1.3.0 的 SQLite 和 OceanBase 走通，seekDB 的业务检查走通但暴露错误分类问题。1.4.0 在这三个后端都报 `unknown_baseline`。评审还回旧版本读取被拒绝的库，核对失败没有改数据。报告写明使用了真实生成与向量服务、关闭 Code、向量为 1024 维，并列出小样本无法证明的生产规模和远端备份恢复。这些是被打回的那个提交的结果，主干后续分别登记了两种发布来源。[PR #2168（MERGED） · 已发布安装包升级矩阵](https://github.com/oceanbase/powercontext/pull/2168#pullrequestreview-5641652176) [主干的已登记升级路径](https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/operate/database-migrations.md)

另一个 seekDB 例子里，测试若一直持有引擎租约，就跳过了最后一个客户端关闭后的真实重启。回归用例移除保活租约，在事务已提交、日志未前进的断点中断，再查询真实中间修订，最后核对原内容和标签。结束版本号正确只能回答走到了哪儿，这个中间断言才能回答经过了哪条恢复路径。[PR #2328（MERGED）](https://github.com/oceanbase/powercontext/pull/2328)

## 延迟指标必须有分母

Rust 词法分析试点先核对输出顺序、重复项和编码一致，再预热同一语料、交替两端顺序，取九轮中位数。作者对一次指定提交的报告列出 12 篇中文文档共 101,036 字符，Python 为 133.866 毫秒，Rust 为 15.118 毫秒。同一短查询连续执行 1,000 次是另一项负载。计时含 Python 与 Rust 间的转换，未计读盘、HTTP、数据库和召回。作者原话是“不能据此声称整个 PowerContext 请求快 8.85 倍”。该 PR 后来把目标扩到默认入口，快照时仍开放。早期试点的结果不能替代新安装物和整条请求路径的验证。[PR #2735（OPEN） · 原始性能测量](https://github.com/oceanbase/powercontext/pull/2735#issuecomment-7038844602 "AlexStocks · 不能据此声称整个 PowerContext 请求快 8.85 倍") [PR #2735（OPEN）](https://github.com/oceanbase/powercontext/pull/2735)

规模实测还要区分风险和已发生的违约。一次 Source 提案中，PsiACE 观察到已有 5,000 条记录时，追加一条会删除 5,000 行、插入 5,001 行。他建议增量维护，或者按预期规模说明全量替换的代价，并明确标作非阻塞，因为当时没有错误结果或违反延迟预算的证据。该 PR 关闭未合入。另一份诊断清理方案则在评审中既有查询计划也有行为反例。前者显示分批清理仍反复排序，后者通过真实 SQLite 证实它会删除在既定保留策略下应留下的记录。[PR #1717（CLOSED，未合入） · 写放大与延迟证据](https://github.com/oceanbase/powercontext/pull/1717#discussion_r4078336625 "PsiACE · Consider incremental updates, or justify full replacement against the expected scale.") [PR #2940（OPEN） · 清理查询计划](https://github.com/oceanbase/powercontext/pull/2940#discussion_r4750728481) [PR #2940（OPEN） · 保留策略反例](https://github.com/oceanbase/powercontext/pull/2940#pullrequestreview-6143756687)

## 原生平台和 CI 结果要读到最后一个动作

Kimi Code 把路径当作工作区绑定键。Windows 上，目录联接和同一路径的大小写变体曾使调用落回默认 Scope。修复后的本机 Node 用例验证了三个入口能找回同一绑定。在 POSIX 上，先折叠 `..` 再跟随符号链接，会得到不同目录。评审用 WSL Ubuntu 的真实链接单独复现，随后复核直接解析原始路径的修订。一个操作系统上的通过不能推翻另一个上的反例。[PR #2043（MERGED） · 错误工作区绑定](https://github.com/oceanbase/powercontext/pull/2043#discussion_r4306010304) [PR #2043（MERGED） · Windows 别名复核](https://github.com/oceanbase/powercontext/pull/2043#discussion_r4307699280) [PR #2043（MERGED） · POSIX 路径反例](https://github.com/oceanbase/powercontext/pull/2043#discussion_r4309881503) [PR #2043（MERGED） · 修正路径顺序](https://github.com/oceanbase/powercontext/pull/2043#discussion_r4311053988)

CI 超时也要写清停在哪里。Gateway 一次评审看到 53 个真实监听器用例全部通过，作业却在清理步骤撞到 20 分钟上限。另一例的升级任务执行后上传证据连接重置，矩阵缺少结果。前者足以报告监听器用例执行成功，后者不足以签署最终发行包升级验收。两者都不能仅凭红色状态推断产品回归，也不能因 PR 后来合入就补记为绿。[PR #2630（MERGED） · 作业清理阶段超时](https://github.com/oceanbase/powercontext/pull/2630#issuecomment-6998616377) [PR #2713（MERGED） · 合入后验收缺口](https://github.com/oceanbase/powercontext/pull/2713#issuecomment-7156169636)
