# 决策导读

按问题选择[七项取舍](preferences-and-biases.md)或下方的决策记录。

## 七项取舍速查

| 问题 | 选择依据 |
| --- | --- |
| 谁来决定 | [谁掌握授权或现场事实](preferences-and-biases.md#一把有约束力的决定交给掌握事实的一方) |
| 能否降级 | [失去哪项保证](preferences-and-biases.md#二看降级会失去哪项保证再决定能否继续) |
| 是否兼容 | [旧引用与重试能否兑现](preferences-and-biases.md#三优先兑现历史引用和可恢复的写入接口形式可以收敛) |
| 哪些可重建 | [证据能否按原版读回](preferences-and-biases.md#四保留当时引用的版本允许重建用于阅读的结果) |
| 何时拆单 | [默认路径可否独立验收](preferences-and-biases.md#五按可独立验证的行为拆单必要时放弃已经写好的实现) |
| 多端共用什么 | [语义共享，能力逐端验证](preferences-and-biases.md#六统一可互操作的语义宿主只承诺自己能证明的能力) |
| 限量会丢谁 | [展示与默认对账的集合](preferences-and-biases.md#七限量前先确定承诺保留的集合) |

## 决策记录

| 决策记录 | 最值得追读的一处争议 |
| --- | --- |
| [001　候选审批与身份分离](001-review-authority.md) | 文档承诺“不能自批”，有审查权限的代理却能批准，最后改了哪一层？ |
| [002　Gateway 的两次准入和重试](002-gateway-admission.md) | Core 不可达、明确拒绝、模型可能已经收到请求，为什么有三种处置？ |
| [003　存储默认值与历史升级](003-storage-and-migrations.md) | 首次选库、接入现有库和开发草稿冻结，分别给用户什么保证？ |
| [004　Atomic Memory 与来源证据](004-memory-and-evidence.md) | 记忆拆成独立修订后，谁仍持有 Source 游标，旧引用如何保留？ |
| [005　上下文准备回执](005-preparation-receipts.md) | 为什么移除已有解释字段，又允许新回执整个缺席？ |
| [006　Handoff 换窗](006-handoff-rollover.md) | 谁准备、谁开窗、谁确认，以及中断后从哪个对象恢复？ |
| [007　Desktop 与本机 Ops](007-desktop-ops.md) | 独立 Ops 能检查哪些故障，当前桌面界面实际接通了哪些操作？ |
| [008　插件重载与版本隔离](008-plugin-reload.md) | 部署目录已经换版，旧请求为何还能读到旧实现？ |
| [009　Source 采集目标与进度](009-source-collection.md) | 目标在采集时转移，已收观察和旧 runner 的检查点各会怎样？ |
| [010　缓存前缀抽取 Atomic Memory](010-cached-prefix-extraction.md) | 缓存命中却更贵，或前缀中出现旧记忆时，本轮如何抽取？ |

## 怎样读出处

[资料范围与状态读法](../README.md#资料范围与读法)标注原快照和定向增量。原评按当轮提交核对。
