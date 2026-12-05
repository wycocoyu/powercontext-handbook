# 工程落地与演进

## 什么时候先写 RFC

用户关终端后记忆失联，服务归谁拉起要先谈个人与托管部署。[独立 Ops 决策](../decisions/007-desktop-ops.md)先定职责再拆实现。DSH 误报已定义的前置条件失败可直接修。换窗 RFC 也可同交兼容参数，只改变草稿准备。 [Issue #1298（CLOSED） · 先议设计][is-1298-c5364906792] [PR #1883（MERGED）][pr-1883] [PR #1783（MERGED）][pr-1783]

已合入的插件 RFC 曾把单请求超时写成终止宿主，后来用真实 Server 与插件进程校正。[超时顺序](../decisions/008-plugin-reload.md#已修订的例外)界定实际支持范围。 [PR #2659（MERGED） · 真实宿主的超时顺序][pr-2659-r5910450361]

## 在合并后的契约上重新生成

改 openapi/powercontext.yaml 后，在合并结果上运行 make api-generate 与 make contract-test。Handoff 分支开发期间主干加了 Dify 生成器。准备回执业务计数通过后，Desktop 生成物与升级声明仍有冲突。须在共同基线上重生两边的语义。 [PR #1783（MERGED） · 合并后补齐消费端][pr-1783-c6097416130] [PR #2258（MERGED） · 主干推进后的冲突][pr-2258-c6519083281] [主干的生成与测试命令][src-agents]

复制安装的插件还有一套类似的流程。Python 的可编辑源在 `src/powercontext_integration_lifecycle/`，只依赖标准库并能跑在 Python 3.9。TypeScript 的共用源在 `integrations/lifecycle/`，只依赖 Node 内置模块。改源后运行 `make integration-lifecycle`，把生成副本一起提交，`make check` 检查漂移。提取 Claude Code 与 Codex 共用流程时，复核仍单独检查 Codex 的失败处理、各宿主 HTTP 预算和 Claude Code 的客户端标识。共用代码照样需要在真正的安装布局里表现出各自的行为。[PR #2682（MERGED） · 宿主差异复核][pr-2682-r5955224908] [主干的集成辅助代码约定][src-agents]

## 开发期累积，发布时冻结

早期两个分支各自新增 v1_5_0_001，改前驱后仍撞号。SQLite、MySQL 注册、指纹与后继编号须一起对齐。现在开发期统一写 000 草稿。 [PR #2004（MERGED） · 并行迁移撞号][pr-2004-d4430857767] [PR #2004（MERGED） · 注册与摘要复核][pr-2004-d4431812303] [PR #2713（MERGED）][pr-2713]

[开发草稿与发布冻结](../rules/docs-rfcs-and-ops.md#开发草稿发布冻结已有库升级)列出发版命令和 wheel 检查。AlexStocks 对显式空基线的复现只给了一句注释，“只跑了自检，完全没有比对基线”。 [PR #2713（MERGED）][pr-2713] [PR #2713（MERGED） · 空基线反例][pr-2713-d4613955724] [PR #2168（MERGED） · 已发布安装包升级矩阵][pr-2168-r5641652176]

## 配置入口和诊断各自承诺什么

显式后端来自环境或配置文件，健康接口仅报就绪。Gateway 证据写失败计数，不改业务结果。框架交出响应、首帧到达与首个可识别模型内容是三个时点，评估首 token 延迟须说明观察位置。 [PR #993（MERGED） · 配置与健康接口修订][pr-993-c4774833822] [PR #2506（MERGED）][pr-2506] [PR #2506（MERGED） · 真实流式响应观测][pr-2506-r5802353846]

## 对外材料随行为一起校正

公开资料须同时检查两种语言的链接与文字。一次修复仅删两行引用，制度另案合入，既往披露另行处理。[三项状态与出处](../rules/docs-rfcs-and-ops.md#公开材料如何清理又如何防止复发) [PR #2633（MERGED） · 当前文本与历史披露][pr-2633-c6854870110] [PR #2633（MERGED）][pr-2633] [PR #2634（MERGED）][pr-2634]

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
