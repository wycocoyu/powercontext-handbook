# 003　首次安装可以选择数据库，已有数据库须显式接入

## 决策背景

早期 PowerMem 安装器默认使用嵌入式 seekDB。报告人遇到的矛盾是，Windows 10 x86_64 上 Server 的健康检查正常，记忆接口却返回 503。初报把 macOS 也列为受影响平台，经追问芯片和依赖版本后，报告人将亲测范围收回到 Windows。这段历史适用于当时的安装器和配置名。[Issue #992（CLOSED） · 报告人缩小复现范围][is-992-c4688919784]

## 备选与决定

把初始化异常统一改为“使用 SQLite”最容易让进程启动，却可能把已有用户导向一个空库。讨论把首次选默认值与已配置后端故障分开。前者可以根据依赖和安装场景选用 SQLite，后者应保留用户选定的库并明确报错。代码评审又发现，显式配置也可能来自环境文件。若默认值选择器只看进程环境，用户写在文件里的数据库会被误判为未配置。改后两条路径读取相同的配置来源。健康入口只给就绪状态，具体异常留给受认证的状态接口和日志。[Issue #992（CLOSED） · 首次与已有安装][is-992-c4762461256] [PR #993（MERGED） · 环境文件反例][pr-993-r4546381739] [PR #993（MERGED） · 配置与健康接口修订][pr-993-c4774833822]

同期，面向单机编码代理的安装脚本直接默认 SQLite。评审追到干净安装的第一次记忆调用，发现默认向量模型还可能依赖 seekDB 的可选包，要求把默认模型和实际安装的依赖配成一套。这两个 PR 回答的分别是安装体验和运行时显式配置，不能据此推定今天任一存储错误都会触发切库。[PR #1031（MERGED） · 干净安装的依赖][pr-1031-c4709640850] [PR #993（MERGED） · 显式配置复核][pr-993-r4587738579]

## 已有数据怎样处理

独立 Ops 启动已有 SQLite 时，由已核实版本的目标 Server 检查私有快照，快照须含已提交的 WAL 内容。只有结构、领域状态、配置和恢复检查都满足，才允许启动。原库在核验期间发生变化就拒绝，管理界面另行发起迁移。正式升级保留受支持版本的接入路径，先计划、备份、停写，再执行与验证。SQLite 与原生数据库各按自身事务和日志语义恢复。[PR #2286（MERGED）][pr-2286] [PR #2286（MERGED） · 快照准入与平台边界][pr-2286-r5692193445] [主干的接入与恢复说明][src-database-migrations]

## 哪些历史要保，哪些可以重建

团队把同一发布周期内的结构改动累积到唯一的 `000` 草稿，发布时冻结为 `vX_Y_Z`。这避免每个 PR 争抢编号或到发版才拼接 SQL。冻结资源与历史摘要要和基线对比，发布包中不得含可变草稿。基于开发草稿的数据库和恢复计划则明确要求重建。评审实际传入空基线参数，发现程序跳过历史比较仍返回成功。合入后的复核确认此缺口已修，同时记录向量升级任务上传证据失败，不能据此确认当时的整套发布验收。[PR #2713（MERGED）][pr-2713] [PR #2713（MERGED） · 空基线反例][pr-2713-d4613955724] [PR #2713（MERGED） · 合入后验收缺口][pr-2713-c7156169636]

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
