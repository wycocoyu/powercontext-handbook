# 设计提案、公开文档与运维迁移

## 设计接受、排期、实现和发布分别看哪份记录

| 想确认什么 | 有效证据 | 一个实例 |
| --- | --- | --- |
| 设计是否接受 | 重大公开接口、持久格式、交接语义和架构变动先讨论替代办法与既有用户的代价，双语 RFC 由维护者记录决定并合入。编号取 RFC 的 PR 号。 | Atomic Memory 的 RFC 确定每条记忆独立修订、抽取进度仍归 Scope。[PR #1809（MERGED）][pr-1809-d4209424617] |
| 是否已安排工作 | 找实际接受的范围、跟进人和实施记录。RFC 合并本身没有确定优先级、负责人或交付日期，跟踪单按需要建立。 | 本机服务的讨论先厘清个人和托管部署的责任，再建议拆实现。[Issue #1298（CLOSED）][is-1298-c5364906792] |
| 能否对用户承诺 | 查合入实现、固定版本上的公开接口与验收，发布能力另查带标签的版本及能力表。实现与已接受文档不一致时，查后续修订。 | Atomic 的实现另有合入 PR。插件超时的双语规范也曾按真实 Server 和插件进程校正，区分请求取消与宿主心跳中断。[PR #1857（MERGED）][pr-1857] [PR #2659（MERGED）][pr-2659-r5910450361] |

提案头部用模板既有字段，可选跟踪单。动机和权衡写在正文里。已有契约的小修复可直接走普通 PR。只有改变设计时才需要重新取得设计共识。[双语 RFC 流程][src-rfcs-readme] [重大技术决定的治理规则][src-governance]

## 公开材料如何清理，又如何防止复发

同一件事留下了三个独立状态。**内容已修。** 一项 RFC 的中英文版原来都指向外部贡献者打不开的资料，中文版的链接文字还点出了客户。修复同时移除两处引用。修改当前正文只改变当前读者看到的内容。原单也单独记录了历史披露与点名许可尚须另行决定。[PR #2633（MERGED）][pr-2633-c6854870110]

**约束已合入。** 随后的规则要求两种语言用中性文字描述用例，引用可公开核查的材料。检查范围包括正文、标题字段、链接文字、示例和提交说明。若需求没有公开链接，把足以理解设计的动机写入两个版本，不替外部当事人确认披露许可。[PR #2634（MERGED）][pr-2634] [贡献指南][src-contributing] [RFC 的公开内容约定][src-rfcs-readme]

**自动检查在快照时仍是开放提案。** 提案把可识别的内网主机名检查接入提交前检查和 CI。作者在原单列出的人工检查项包括公开托管平台上的私有空间、未列举域名和客户名称。复核时应让外部读者能顺着链接查到同一依据，并逐一比较双语文本，不能把已有书面规则误报为这项 CI 门禁已经上线。[PR #2635（OPEN）][pr-2635] [PR #2635（OPEN）][pr-2635-c6857406158]

## 开发草稿、发布冻结、已有库升级

| 时点 | 要做什么 | 不满足时如何处理 |
| --- | --- | --- |
| 多个 PR 同时改结构 | 在合并结果上把尚未发布的变更汇入同一个 `000`，同步 SQLite 和原生后端的 SQL、布局、资源摘要与来源注册。 | 早期不同分支各自通过结构自检仍出现迁移撞号。已进入基线的冻结修订保持原身份。已用旧草稿建立的开发库和恢复计划重新建。[PR #2004（MERGED）][pr-2004-d4430857767] [PR #2713（MERGED）][pr-2713-d4637671599] |
| 准备发布 | 先运行 `make version-bump VERSION=X.Y.Z`，再运行 `make schema-freeze VERSION=X.Y.Z`。先在临时副本转换并验证，再写回版本名与资源。没有待发布结构变化就不新增修订。 | 查看实际冻结后各后端是否可以加载。一次复核发现只改了顶层名，原生布局里的检查点还引用草稿名。[PR #2713（MERGED）][pr-2713-d4626842653] [主干发布约定][src-agents] |
| 交付发行物 | 执行 `make schema-release-check`、`make release-check` 及发行包升级验收，查实际构建的 wheel，并记录版本、schema head 和兼容理由。 | 尚有 `000` 时拒绝发布。对支持的历史版本，用旧发行包启动 Server 写入数据，再用新包迁移，按后端分别读回、重启并重复执行。[PR #2713（MERGED）][pr-2713] [PR #2168（MERGED）][pr-2168-r5641652176] [发行物升级声明][src-upgrade-support] |

部署侧把安装新程序和升级数据库分成两个操作。先用目标部署配置运行 `status`、`plan`，核对来源、备份及停服条件。经确认执行 `apply` 后用 `verify` 查实际结构，再读回历史对象。1.4.0 发行包生成的库有自己的桥接来源，不能按相似版本名直接盖上中间检查点。独立扩展表的数据需要保留，无法解释且可能丢数据的结构在写前拒绝。[PR #2394（MERGED）][pr-2394-d4441009004] [数据库迁移操作与支持范围][src-database-migrations]

固定主干的自动发布验收指定 1.3.0 为来源，覆盖三个后端与向量、Code 开关的 12 个配置组合。1.4.0 的桥接仍登记在迁移链上，但不属于这套自动验收。发布检查全绿时，说明中也须保留这个范围。[发行包的来源与配置清单][src-upgrade-support] [迁移指南中的验收口径][src-database-migrations-l109]

[pr-1809-d4209424617]: https://github.com/oceanbase/powercontext/pull/1809#discussion_r4209424617
[is-1298-c5364906792]: https://github.com/oceanbase/powercontext/issues/1298#issuecomment-5364906792
[pr-1857]: https://github.com/oceanbase/powercontext/pull/1857
[pr-2659-r5910450361]: https://github.com/oceanbase/powercontext/pull/2659#pullrequestreview-5910450361
[src-rfcs-readme]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/rfcs/README.md
[src-governance]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/GOVERNANCE.md
[pr-2633-c6854870110]: https://github.com/oceanbase/powercontext/pull/2633#issuecomment-6854870110
[pr-2634]: https://github.com/oceanbase/powercontext/pull/2634
[src-contributing]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/CONTRIBUTING.md
[pr-2635]: https://github.com/oceanbase/powercontext/pull/2635
[pr-2635-c6857406158]: https://github.com/oceanbase/powercontext/pull/2635#issuecomment-6857406158
[pr-2004-d4430857767]: https://github.com/oceanbase/powercontext/pull/2004#discussion_r4430857767
[pr-2713-d4637671599]: https://github.com/oceanbase/powercontext/pull/2713#discussion_r4637671599
[pr-2713-d4626842653]: https://github.com/oceanbase/powercontext/pull/2713#discussion_r4626842653
[src-agents]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/AGENTS.md
[pr-2713]: https://github.com/oceanbase/powercontext/pull/2713
[pr-2168-r5641652176]: https://github.com/oceanbase/powercontext/pull/2168#pullrequestreview-5641652176
[src-upgrade-support]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/release/upgrade-support.json
[pr-2394-d4441009004]: https://github.com/oceanbase/powercontext/pull/2394#discussion_r4441009004
[src-database-migrations]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/operate/database-migrations.md
[src-database-migrations-l109]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/operate/database-migrations.md#L109
