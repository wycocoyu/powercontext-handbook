# 系统职责、所有权与架构债务

## 从出错的动作找到负责模块

| 模块 | 它掌握的事实与决定 | 应当停在哪里 |
| --- | --- | --- |
| Core 协议与内置领域服务 | 核心包组合 Source、Artifact、Trigger。各制品族实现内容、修订、审核、上下文准备与领域策略。Trigger 根据输入返回下一状态与动作。 | 组合根不读取环境或启动调度。打开数据库、决定何时运行 worker 是应用入口或 Builtin Runtime 的职责。[组合根实现][src-context] [Core 与 Builtin 的分工][src-core-protocol] |
| Server Runtime | 装配部署配置、认证、运行时及后台处理，对外提供 HTTP、可选 MCP 和受权诊断。一次 `prepare` 的可选回执来自同一执行。 | 传输层应保留调用者、Scope、版本和错误语义。领域约束应覆盖非 HTTP 调用。固定版本仍有一部分规则留在路由，详见下表。[Server 路由][src-app] [准备执行][src-prepared-context] |
| 持久层与迁移 | SQLite、嵌入式 seekDB、OceanBase MySQL 模式各维护实际结构、事务及索引。保留 Source 材料、不可变修订和处理进度，能从权威记录重建投影。 | 启动检查就绪与兼容性，结构转换交给显式迁移。SQLite 上的行为不能替代原生后端的索引、布局、断点恢复或旧包升级验收。[数据库就绪检查][src-server-readiness] [迁移与后端支持][src-database-migrations] [PR #2168（MERGED）][pr-2168-r5641652176] |
| Rust Gateway | 处理模型协议、渲染载荷、执行 Core 裁决，管理实际发送、缓冲、取消和响应交付。 | 目标与有效期来自受信裁决，传输层报告结果不明时不重放。策略决定留在 Core。进程级模拟上游只能证明本段传输。[执行器][src-executor] [PR #2307（MERGED）][pr-2307-r5710255070] [PR #2630（MERGED）][pr-2630] |
| Python Client、HTTP 与 MCP | Client 对运行中的 Server 做类型化调用，HTTP 以 OpenAPI 为公开契约，MCP 将其中选定操作投影成工具。 | 缺某工具需查能力声明。在工具上标写操作、提示确认，都不能替代 Server 的权限检查。公开包导出和实际服务路由都要可用。[接口清单][src-interfaces] [Server 的 MCP 入口][src-mcp] [PR #1949（MERGED）][pr-1949-d4284741962] [PR #2041（MERGED）][pr-2041] |
| Desktop 与独立 Ops | 产品模式能保存和激活连接、读取所选 Scope 的记忆。安装弹窗只在预览中模拟。原生桥已存在，设计由 Desktop 展示计划并确认。Ops 有自己的解释器、可信目标绑定和持久操作结果，可检查受管 Server。 | 界面关闭不决定 Server 生命周期，渲染进程也不能替换任意可执行文件。断线后按原操作引用查结果。安装、数据库迁移与启动分别验收。[桌面入口与独立 Ops](../decisions/007-desktop-ops.md#固定版本的界面接通了哪些操作) [原生桥][src-ops-bridge] [Ops 目标协议][src-local-server-ops] [PR #2190（MERGED）][pr-2190] |
| 前端、Dashboard 与插件 | Server 提供 Dashboard 外壳。知识库的 React 源编译为随插件提交的静态资源。页面经宿主桥访问 API，插件在专属存储管理文档业务数据。框架掌握公共制品写入、授权和版本前置条件。 | 页面按精确 Scope、文档与修订读取，编辑用制品接口。解析结果另按内容、格式和解析器版本辨认。[分块位置对照](../review/common-pitfalls.md#知识库解析的分块位置) 生产运行无需另起前端服务。插件更新若加载失败，已工作的注册应继续提供服务。[知识库前端与产物][src-knowledge-base-readme] [插件开发接口][src-plugins] [PR #2638（MERGED）][pr-2638-d4570664089] [PR #2616（MERGED）][pr-2616-c6874613922] |

**技术分层与正式维护名单的粒度不同。** 名单把公共 API、SDK、存储迁移、插件框架等列入 Core。Rust 模型转发归 Gateway，桌面安装与平台适配归 Desktop，知识库前后端及业务存储归知识库。另有使用这些服务的社区机器人 pc-mate。独立网站、CI 等无法归入具体模块时可用 other 兜底。现任负责人及正式权限以维护名单和治理文件为准。[模块维护登记][src-maintainers] [正式评审权限][src-governance]

## 持久层该用哪种恢复方式

| 想恢复什么 | 用什么 | 重开后核对什么 |
| --- | --- | --- |
| 整个部署或指定时间点 | 后端原生备份与部署配置 | 按部署恢复目标核实库、绑定与运行环境。 |
| 搬指定的完整 Scope | 可移植逻辑归档 | 按旧引用读取同一修订，按承诺搜索，重复恢复仍指向同一对象。 |
| 升级现有数据库 | 针对原后端和来源版本的迁移 | 读旧数据，写新数据，再验重启与中断续跑。 |

逻辑归档保存领域身份、历史和证据。访问绑定留在部署侧，派生索引在目标端重建。归档校验和正确只说明字节相符。若回执仍是 `projections_ready=false`，即使权威记录已提交，正常 Server 也会拒绝启动，须以同一归档在显式恢复入口续跑。[PR #1561（MERGED） · 跨后端搬迁的取舍][pr-1561-d4324379106] [PR #1561（MERGED） · 已入库却搜不到][pr-1561-r5599088021] [三种恢复目标][src-portable-archive-l16] [未完成的回执][src-portable-archive-l159] [历史升级](../decisions/003-storage-and-migrations.md)

## 跨模块问题从哪里查

- **采集。** 设备 runner 拉取指派目标，Server 验证注册身份并提交进度。[目标权限与事务](../decisions/009-source-collection.md)
- **模型路由。** 订阅适配器还原响应语义，Gateway 执行 Core 的发送和释放决定。[订阅协议转换](../decisions/002-gateway-admission.md#换协议后谁决定已经完成)
- **实验。** Evaluation 按每次尝试记录已知用量和可评分样本。下表 A9 描述生产推理记账。[实验用量账](../practices/testing-and-verification.md#失败回合的-token-怎么记)
- **外发。** pc-mate 生成提案后，由维护者批准具体待发动作，报告人另行确认解决。[谁批准什么](../decisions/001-review-authority.md#谁批准什么)

## 对照开放的架构议题

原始架构调查以 `e4efb39b` 为基线，后续在 `1190dcbb` 复查，状态评论又以 `0b60e52a` 更新。本手册的代码对照是 `07f41904`。调查单仍开放，表中“已合入”只指列明的具体约束，不能把原文中所有建议当成当前缺陷或已排期的重构。[Issue #2085（OPEN）][is-2085] [Issue #2085（OPEN）][is-2085-c6678661105]

| 调查项 | 已经落地的变化 | 仍属建议或局部债务 |
| --- | --- | --- |
| A1 包依赖 | 合入的分层改动移走 Builtin 对上层 Server 的运行时依赖，把授权代码移入 Builtin 等合适位置。[PR #2244（MERGED）][pr-2244] | 检索执行上下文仍有 `Any` 字段，Atomic 代码仍读授权对象的私有延迟审计状态。Profile 与 Review 等族间耦合也在调查表内。[检索上下文][src-search-l54] [Atomic 的授权访问][src-atomic-memory-l266] |
| A2–A4 中心文件、传输层规则与族分支 | 调查未把这三项登记为完成。可直接定位 Handoff 的接收者检查、回执身份预留与提交，以及候选批准重试的路由处理。[Handoff 路由][src-app-l4900] [审批路由][src-app-l6129] | 缩小中心文件，把跨入口均须成立的约束移向领域服务，集中重复的族特例，均属架构建议。单有这份清单不会阻塞所有触及这些文件的 PR。[Issue #2085（OPEN）][is-2085-c6678661105] |
| A5 路由与契约 | Dream、Tag 和 Atomic 状态路由已分别修正空白 Scope 的校验。特定参数现在能在 HTTP 边界被正确拒绝。[PR #2494（MERGED）][pr-2494] [PR #2502（MERGED）][pr-2502] | 全部手写 Path / Query 与 OpenAPI 的自动比对，仍是更大的问题。修复若干路由不证明整个契约已无漂移。[Issue #2085（OPEN）][is-2085-c6678661105] |
| A6–A8 宿主、Client、测试 | 宿主生命周期 helper 已有共用源。安装角色也已有隔离冒烟检查，且一批只固定内部实现的测试已移除。[PR #2682（MERGED）][pr-2682-r5955224908] [PR #2397（MERGED）][pr-2397] [角色冒烟入口][src-ci-role-smoke] | 能力清单未描述所有 hook 行为。客户端与服务管理建议仍开放。角色能安装、能启动与跑完该角色全部行为测试有不同证据。[Issue #2085（OPEN）][is-2085-c6678661105] |
| A9 用量和其他项目 | 整次调用最终成功，或启用强制推理保护时，已知的失败尝试用量会计入。[Issue #2085（OPEN）][is-2085-c6678661105] | 在默认（disabled）或影子（shadow）模式下，整次调用失败时的用量仍未完整计入。Code 模块边界和按 Scope 的花费上限也仍待处理。架构讨论里的推断须另以功能证据确认。[Issue #2085（OPEN）][is-2085-c6678661105] |

同一调查也有已经解决的具体问题。带工作目录元数据的 Source 曾令归档失败，已合入的修复保留权威材料和摘要，并在 SQLite 上验证导出、恢复、重启和再次恢复。另一项只安装核心包时的插件导入故障随旧模块移除而消失。它们可以按对应变更结案，不能据此把整张架构调查一并结案。[PR #2572（MERGED）][pr-2572-r5839708751] [PR #2616（MERGED）][pr-2616] [Issue #2085（OPEN）][is-2085-c6678661105]

[src-context]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/context.py
[src-core-protocol]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/development/core-protocol.md
[src-app]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/server/app.py
[src-prepared-context]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/builtin/runtime/prepared_context.py
[src-server-readiness]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/builtin/persistence/migrations/server_readiness.py
[src-database-migrations]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/operate/database-migrations.md
[pr-2168-r5641652176]: https://github.com/oceanbase/powercontext/pull/2168#pullrequestreview-5641652176
[src-executor]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/gateway/crates/pc-gateway-core/src/executor.rs
[pr-2307-r5710255070]: https://github.com/oceanbase/powercontext/pull/2307#pullrequestreview-5710255070
[pr-2630]: https://github.com/oceanbase/powercontext/pull/2630
[src-interfaces]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/develop/interfaces.md
[src-mcp]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/server/mcp.py
[pr-1949-d4284741962]: https://github.com/oceanbase/powercontext/pull/1949#discussion_r4284741962
[pr-2041]: https://github.com/oceanbase/powercontext/pull/2041
[src-ops-bridge]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/desktop/src-tauri/src/ops_bridge.rs
[src-local-server-ops]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/operate/local-server-ops.md
[pr-2190]: https://github.com/oceanbase/powercontext/pull/2190
[src-knowledge-base-readme]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/frontend/knowledge-base/README.md
[src-plugins]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/develop/plugins.md
[pr-2638-d4570664089]: https://github.com/oceanbase/powercontext/pull/2638#discussion_r4570664089
[pr-2616-c6874613922]: https://github.com/oceanbase/powercontext/pull/2616#issuecomment-6874613922
[src-maintainers]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/MAINTAINERS.md
[src-governance]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/GOVERNANCE.md
[pr-1561-d4324379106]: https://github.com/oceanbase/powercontext/pull/1561#discussion_r4324379106
[pr-1561-r5599088021]: https://github.com/oceanbase/powercontext/pull/1561#pullrequestreview-5599088021
[src-portable-archive-l16]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/operate/portable-archive.md#L16-L23
[src-portable-archive-l159]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/operate/portable-archive.md#L159-L166
[is-2085]: https://github.com/oceanbase/powercontext/issues/2085
[is-2085-c6678661105]: https://github.com/oceanbase/powercontext/issues/2085#issuecomment-6678661105
[pr-2244]: https://github.com/oceanbase/powercontext/pull/2244
[src-search-l54]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/artifacts/search.py#L54-L63
[src-atomic-memory-l266]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/builtin/runtime/atomic_memory.py#L266
[src-app-l4900]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/server/app.py#L4900-L4928
[src-app-l6129]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/server/app.py#L6129-L6155
[pr-2494]: https://github.com/oceanbase/powercontext/pull/2494
[pr-2502]: https://github.com/oceanbase/powercontext/pull/2502
[pr-2682-r5955224908]: https://github.com/oceanbase/powercontext/pull/2682#pullrequestreview-5955224908
[pr-2397]: https://github.com/oceanbase/powercontext/pull/2397
[src-ci-role-smoke]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/scripts/ci_role_smoke.py
[pr-2572-r5839708751]: https://github.com/oceanbase/powercontext/pull/2572#pullrequestreview-5839708751
[pr-2616]: https://github.com/oceanbase/powercontext/pull/2616
