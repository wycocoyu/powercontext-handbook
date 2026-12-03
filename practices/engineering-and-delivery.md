# 工程落地与演进

## 什么时候先写 RFC

“终端关了，代理就用不了记忆”是一个故障现象，却不足以决定由插件、Server CLI 还是系统服务负责拉起进程。PsiACE 要求先在 RFC 中谈清个人与托管部署的责任，再用跟踪单拆实现。若既有契约已经清楚，修复可以更短。DSH 把 Server 的前置条件失败误报为掉线，作者直接用返回码、调用方表现、修复后的错误映射组成一个 PR。Handoff 换窗则是中间情形，双语 RFC 和向后兼容的初始参数一起提交，理由仅影响草稿准备，交接权限和持久内容身份仍按既有契约。[Issue #1298（CLOSED） · 先议设计][is-1298-c5364906792] [PR #1883（MERGED）][pr-1883] [PR #1783（MERGED）][pr-1783]

RFC 合并以后也有维护责任。插件旧 RFC 写成单个请求超时即终止宿主，实际实现细分了请求超时与宿主心跳中断。文档修正时，hidb4ai 用正在运行的 Server 和真实插件进程核对了一遍超时顺序。读接受日期可以确定何时同意方向。要向用户说明实际行为，还须查实施及后续修订。[PR #2659（MERGED） · 真实宿主的超时顺序][pr-2659-r5910450361]

## 在合并后的契约上重新生成

HTTP 改动从 `openapi/powercontext.yaml` 开始，运行 `make api-generate` 与 `make contract-test`。最容易漏的是分支开发期间新增的消费端。Handoff 增加可选参数后，主干已经多了 Dify、Desktop 契约检查。作者在合并主干后补进 Dify 生成器，重新生成契约和工具描述。准备回执的另一轮评审中，业务计数已经核对正确，仍因 Desktop 生成物和升级声明在新主干上冲突而要求重做。新基线同时改变两端时，只选一边生成文件会丢另一边已经接受的语义。[PR #1783（MERGED） · 合并后补齐消费端][pr-1783-c6097416130] [PR #2258（MERGED） · 主干推进后的冲突][pr-2258-c6519083281] [主干的生成与测试命令][src-agents]

复制安装的插件还有一套类似的流程。Python 的可编辑源在 `src/powercontext_integration_lifecycle/`，只依赖标准库并能跑在 Python 3.9。TypeScript 的共用源在 `integrations/lifecycle/`，只依赖 Node 内置模块。改源后运行 `make integration-lifecycle`，把生成副本一起提交，`make check` 检查漂移。提取 Claude Code 与 Codex 共用流程时，复核仍单独检查 Codex 的失败处理、各宿主 HTTP 预算和 Claude Code 的客户端标识。共用代码照样需要在真正的安装布局里表现出各自的行为。[PR #2682（MERGED） · 宿主差异复核][pr-2682-r5955224908] [主干的集成辅助代码约定][src-agents]

## 开发期累积，发布时冻结

早期两条独立 PR 都新增 `v1_5_0_001`，各自在分支内都能形成自洽的摘要。另一条合入后，只调整前驱并未解决撞号。评审一直追到 SQLite、MySQL 两套注册、指纹与后继编号一起对齐。后来的单一 `000` 草稿制度直接去掉了逐 PR 分配正式编号的工作。这里记录的是先后两种做法。[PR #2004（MERGED） · 并行迁移撞号][pr-2004-d4430857767] [PR #2004（MERGED） · 注册与摘要复核][pr-2004-d4431812303] [PR #2713（MERGED）][pr-2713]

开发时把变更并入 `000`，同步后端资源、快照、注册和摘要，检查与合并基线的差异。准备发布时执行 `make schema-freeze VERSION=X.Y.Z`，在临时副本验证转换后才写回，再用 `make schema-release-check` 验发布状态。实际 wheel 也要查，不让草稿随包交付。已发布资源须保持历史摘要。开发期结构自检、旧版本安装包升级、最终发行包验收各有各的证据。AlexStocks 对空基线返回成功的复现只给了一句注释，“只跑了自检，完全没有比对基线”。[PR #2713（MERGED）][pr-2713] [PR #2713（MERGED） · 空基线反例][pr-2713-d4613955724] [PR #2168（MERGED） · 已发布安装包升级矩阵][pr-2168-r5641652176]

## 配置入口和诊断各自承诺什么

数据库默认值评审要求进程环境与环境文件共用同一项显式配置判定。启动异常的详情放在认证后的状态接口和日志，公开健康接口只给粗粒度就绪结果。同理，Gateway 的证据记录保留请求关联、尝试、释放状态和已知用量，慢写或写失败通过队列丢弃与失败计数暴露，不改业务判定。流式响应中，框架交出响应、第一帧字节和第一帧可识别模型内容发生在不同时间，不能用任一时刻冒充模型首个令牌耗时。[PR #993（MERGED） · 配置与健康接口修订][pr-993-c4774833822] [PR #2506（MERGED）][pr-2506] [PR #2506（MERGED） · 真实流式响应观测][pr-2506-r5802353846]

## 对外材料随行为一起校正

双语同步也包括删减。一份 RFC 的两种语言都链接到外人打不开的需求资料，只有中文链接文字还点出了客户。作者从两个版本同时删除，在原单提醒这只改了当前内容，历史披露与是否可点名仍须另作决定。原 PR 合入时仅包含两行修正。把公开引用、匿名描述和双语脱敏写进项目规则的是另一份已合入的 PR。看合入提交和作者的事后说明，才能把具体修复和制度变更归到正确位置。[PR #2633（MERGED） · 当前文本与历史披露][pr-2633-c6854870110] [PR #2633（MERGED）][pr-2633] [PR #2634（MERGED）][pr-2634]

[is-1298-c5364906792]: https://github.com/oceanbase/powercontext/issues/1298#issuecomment-5364906792 "PsiACE · Once accepted, a tracking issue can track progress and split the implementation."
[pr-1883]: https://github.com/oceanbase/powercontext/pull/1883
[pr-1783]: https://github.com/oceanbase/powercontext/pull/1783
[pr-2659-r5910450361]: https://github.com/oceanbase/powercontext/pull/2659#pullrequestreview-5910450361
[pr-1783-c6097416130]: https://github.com/oceanbase/powercontext/pull/1783#issuecomment-6097416130
[pr-2258-c6519083281]: https://github.com/oceanbase/powercontext/pull/2258#issuecomment-6519083281
[src-agents]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/AGENTS.md
[pr-2682-r5955224908]: https://github.com/oceanbase/powercontext/pull/2682#pullrequestreview-5955224908
[pr-2004-d4430857767]: https://github.com/oceanbase/powercontext/pull/2004#discussion_r4430857767
[pr-2004-d4431812303]: https://github.com/oceanbase/powercontext/pull/2004#discussion_r4431812303
[pr-2713]: https://github.com/oceanbase/powercontext/pull/2713
[pr-2713-d4613955724]: https://github.com/oceanbase/powercontext/pull/2713#discussion_r4613955724 "AlexStocks · 只跑了自检，完全没有比对基线"
[pr-2168-r5641652176]: https://github.com/oceanbase/powercontext/pull/2168#pullrequestreview-5641652176
[pr-993-c4774833822]: https://github.com/oceanbase/powercontext/pull/993#issuecomment-4774833822
[pr-2506]: https://github.com/oceanbase/powercontext/pull/2506
[pr-2506-r5802353846]: https://github.com/oceanbase/powercontext/pull/2506#pullrequestreview-5802353846
[pr-2633-c6854870110]: https://github.com/oceanbase/powercontext/pull/2633#issuecomment-6854870110
[pr-2633]: https://github.com/oceanbase/powercontext/pull/2633
[pr-2634]: https://github.com/oceanbase/powercontext/pull/2634
