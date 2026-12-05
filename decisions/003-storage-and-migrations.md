# 003　首次安装可以选择数据库，已有数据库须显式接入

## 决策背景

早期 PowerMem 默认嵌入式 seekDB。报告人能在 Windows 10 x86_64 复现健康检查正常、记忆接口却返回 503，追问后收回了 macOS 的亲测声明。 [Issue #992（CLOSED） · 报告人缩小复现范围][is-992-c4688919784]

## 备选与决定

早期首次选库可按安装条件选 SQLite。已有库故障若静默换为空库，用户会看不到原数据。进程环境和环境文件都要识别为显式配置。健康接口仅报就绪，异常详情留给认证后的状态接口。 [Issue #992（CLOSED） · 首次与已有安装][is-992-c4762461256] [PR #993（MERGED） · 环境文件反例][pr-993-r4546381739] [PR #993（MERGED） · 配置与健康接口修订][pr-993-c4774833822]

早期单机安装脚本默认 SQLite，第一次记忆调用却可能缺默认模型的依赖。12-05 的 Agent 安装指南建议，新本机部署有匹配 Server Python 的 wheel 时选 embedded seekdb（Linux x86_64/arm64、glibc ≥2.28，或 macOS 15+ Intel/Apple Silicon）。原生 Windows、musl 等无兼容 wheel 时选 SQLite，WSL2 看 Linux 环境。下载或索引失败不能自动切库。指南只改安装建议，Docker 镜像的 seekdb 默认值由另一提交落实。 [PR #3049（MERGED） · 12-05 增量][v3-pr-3049] [首装判断][v3-agent-install-md-l44-l48] [发行版边界][v3-agent-install-md-l104-l116] [PR #3012（MERGED） · 12-05 增量][v3-pr-3012] [镜像默认值][v3-dockerfile-l32-l55] [PR #1031（MERGED） · 干净安装的依赖][pr-1031-c4709640850] [PR #993（MERGED） · 显式配置复核][pr-993-r4587738579]

## 已有数据怎样处理

独立 Ops 启动已有 SQLite 时，由已核实版本的目标 Server 检查私有快照，快照须含已提交的 WAL 内容。只有结构、领域状态、配置和恢复检查都满足，才允许启动。原库在核验期间发生变化就拒绝，管理界面另行发起迁移。正式升级保留受支持版本的接入路径，先计划、备份、停写，再执行与验证。SQLite 与原生数据库各按自身事务和日志语义恢复。[PR #2286（MERGED）][pr-2286] [PR #2286（MERGED） · 快照准入与平台边界][pr-2286-r5692193445] [主干的接入与恢复说明][src-database-migrations]

## 哪些历史要保，哪些可以重建

开发期多项变更合入同一 000 草稿，发布时冻结。已发布资源须与历史基线比较，发行包不得带草稿。开发库与草稿恢复计划可重建。[空基线反例](../rules/coding-and-contracts.md#让生成物检查能证明它确实比过)已修，当时向量升级证据上传失败仍限制发布验收。 [PR #2713（MERGED）][pr-2713] [PR #2713（MERGED） · 空基线反例][pr-2713-d4613955724] [PR #2713（MERGED） · 合入后验收缺口][pr-2713-c7156169636]

[is-992-c4688919784]: https://github.com/oceanbase/powercontext/issues/992#issuecomment-4688919784
[is-992-c4762461256]: https://github.com/oceanbase/powercontext/issues/992#issuecomment-4762461256 "wayyoungboy · fail clearly instead of silently switching to a fresh SQLite database."
[pr-993-r4546381739]: https://github.com/oceanbase/powercontext/pull/993#pullrequestreview-4546381739
[pr-993-c4774833822]: https://github.com/oceanbase/powercontext/pull/993#issuecomment-4774833822
[pr-1031-c4709640850]: https://github.com/oceanbase/powercontext/pull/1031#issuecomment-4709640850
[pr-993-r4587738579]: https://github.com/oceanbase/powercontext/pull/993#pullrequestreview-4587738579
[pr-2286]: https://github.com/oceanbase/powercontext/pull/2286
[pr-2286-r5692193445]: https://github.com/oceanbase/powercontext/pull/2286#pullrequestreview-5692193445
[src-database-migrations]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/operate/database-migrations.md
[pr-2713]: https://github.com/oceanbase/powercontext/pull/2713
[pr-2713-d4613955724]: https://github.com/oceanbase/powercontext/pull/2713#discussion_r4613955724 "AlexStocks · 只跑了自检，完全没有比对基线"
[pr-2713-c7156169636]: https://github.com/oceanbase/powercontext/pull/2713#issuecomment-7156169636
[v3-pr-3049]: https://github.com/oceanbase/powercontext/pull/3049
[v3-agent-install-md-l44-l48]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/docs/en/docs/get-started/agent-install.md#L44-L48
[v3-agent-install-md-l104-l116]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/docs/en/docs/get-started/agent-install.md#L104-L116
[v3-pr-3012]: https://github.com/oceanbase/powercontext/pull/3012
[v3-dockerfile-l32-l55]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/docker/Dockerfile#L32-L55
