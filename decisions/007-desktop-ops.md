# 007　Desktop 提出操作，独立 Ops 管理本机服务

## 决策背景

用户关掉前台终端，下一次代理会话就可能没有召回与采集。最方便的设想是让 Server CLI 常驻，或者让发现故障的插件顺手将它启动。PsiACE 在讨论中把安装方式分开，个人环境可以通过分发层安装原生用户服务，托管环境由容器或管理员维护。插件负责报告不可用，`doctor` 给出诊断。他随后要求先通过 RFC，再拆各平台实现。[Issue #1298（CLOSED） · 服务责任划分][is-1298-c5364891042] [Issue #1298（CLOSED） · 先议设计][is-1298-c5364906792]

## 备选与依据

服务维护涉及持续的安装、状态查询和卸载，公开命令定在 `powercontext service`。从同一讨论里剥离了另一项要求，即配置传递可单独处理，无须作为服务接口正式可用的先决条件。Desktop 选择 Tauri、受约束的 Rust 宿主和独立的 Python Server。关闭界面不应改变 Server 的生命周期。若把修复工具装在被修的解释器中，解释器一旦缺失，连检查注册信息都做不到。[PR #1299（MERGED） · 生命周期命令][pr-1299-d3828233098] [PR #1299（MERGED） · 分离配置传递][pr-1299-d3828233095] [PR #1455（MERGED）][pr-1455] [PR #2190（MERGED）][pr-2190]

## 独立 Ops 与原生桥

Ops 有独立运行环境。可信启动方固定目标解释器、Server 版本和状态目录。设计要求接入 Ops 的界面先展示计划，用户确认后才执行。原生桥已实现受约束的调用，调用方不能在请求中改选任意可执行文件。[Desktop 原生桥][src-ops-bridge] Ops 持久保存操作尝试和结果。断线或重开界面后按操作引用查询。若原生命令可能还在执行，就阻止后续变更，直到能够核实结果。已保存的 Desktop 连接配置也只供选择，激活连接与 Scope 由用户显式完成。[PR #2190（MERGED）][pr-2190] [主干的目标绑定与操作恢复][src-local-server-ops] [主干的连接与重开行为][src-desktop-readme-zh]

## 固定版本的界面接通了哪些操作

| 用户动作 | 产品模式下的实际入口 |
| --- | --- |
| 保存连接 | 连接编辑器保存配置。用户明确激活已有 Server，再选择可访问的 Scope。[连接与身份][src-desktop-readme-zh-l47] |
| 读取记忆 | 激活后在所选 Scope 搜索并读取精确修订。运维就绪探测被拒时，按原有业务权限判断能否继续。[记忆页入口][src-desktop-readme-zh-l9] [PR #2361（MERGED） · 就绪观察与业务授权][pr-2361-r5772325500] |
| 安装本机服务 | 总览只在 `previewMode` 启用，服务页只在 `model.simulated` 启用。两处回调都等待计时器再更新界面。产品模式显示不可用并禁用安装按钮。[总览回调][src-app-l804] [服务页回调][src-serviceagentworkspace-l1108] [按钮条件][src-localservicedeploymentdialog-l145] |
| 所选服务掉线 | 12-05，macOS/Windows 的 Tauri 产品模式可开启原生通知。活动连接须先可达，再出现规定的网络、超时、服务或未就绪错误，同次掉线只提示一次。安装按钮仍按上述两个预览条件启用。 [PR #3033（MERGED） · 12-05 增量][v3-pr-3033] [平台、开关与触发][v3-desktop-preferences-ts-l119-l165] [总览安装][v3-app-tsx-l826-l836] [服务页安装][v3-serviceagentworkspace-tsx-l1107-l1118] |

预览计时结束只证明模拟流程走完。本机安装需从产品入口追到原生调用，再查受管服务的操作结果。 [PR #2730（MERGED） · 产品模式的操作边界][pr-2730-d4649109173]

## 两种不同的验收

“能管理已有数据库”由目标 Server 对快照作准入，Ops 不在启动时顺手迁移。“能交付桌面安装包”还要证明实际打包工具、资源清单和对应平台的安装历程。打包评审中，小清单可用，真实数量的资源却使环境变量超过进程上限。改为目录映射后，评审用固定版本 Tauri 和全尺寸样本确认能走到构建前置步骤。同一时刻 Linux CI 仍停在系统依赖安装。代码修复、平台运行和正式分发各要有自己的证据。[PR #2286（MERGED） · 快照准入与平台边界][pr-2286-r5692193445] [PR #2503（MERGED） · 全尺寸资源反例][pr-2503-r5796693065] [PR #2503（MERGED） · 打包修复复核][pr-2503-r5802408456]

[is-1298-c5364891042]: https://github.com/oceanbase/powercontext/issues/1298#issuecomment-5364891042
[is-1298-c5364906792]: https://github.com/oceanbase/powercontext/issues/1298#issuecomment-5364906792 "PsiACE · Once accepted, a tracking issue can track progress and split the implementation."
[pr-1299-d3828233098]: https://github.com/oceanbase/powercontext/pull/1299#discussion_r3828233098
[pr-1299-d3828233095]: https://github.com/oceanbase/powercontext/pull/1299#discussion_r3828233095
[pr-1455]: https://github.com/oceanbase/powercontext/pull/1455
[pr-2190]: https://github.com/oceanbase/powercontext/pull/2190
[src-ops-bridge]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/desktop/src-tauri/src/ops_bridge.rs
[src-local-server-ops]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/operate/local-server-ops.md
[src-desktop-readme-zh]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/desktop/README.zh.md
[src-desktop-readme-zh-l47]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/desktop/README.zh.md#L47-L59
[src-desktop-readme-zh-l9]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/desktop/README.zh.md#L9-L19
[pr-2361-r5772325500]: https://github.com/oceanbase/powercontext/pull/2361#pullrequestreview-5772325500
[src-app-l804]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/desktop/ui/src/app/App.tsx#L804-L834
[src-serviceagentworkspace-l1108]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/desktop/ui/src/app/ServiceAgentWorkspace.tsx#L1108-L1134
[src-localservicedeploymentdialog-l145]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/desktop/ui/src/app/LocalServiceDeploymentDialog.tsx#L145-L165
[pr-2730-d4649109173]: https://github.com/oceanbase/powercontext/pull/2730#discussion_r4649109173
[pr-2286-r5692193445]: https://github.com/oceanbase/powercontext/pull/2286#pullrequestreview-5692193445
[pr-2503-r5796693065]: https://github.com/oceanbase/powercontext/pull/2503#pullrequestreview-5796693065
[pr-2503-r5802408456]: https://github.com/oceanbase/powercontext/pull/2503#pullrequestreview-5802408456
[v3-pr-3033]: https://github.com/oceanbase/powercontext/pull/3033
[v3-desktop-preferences-ts-l119-l165]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/desktop/ui/src/app/desktop-preferences.ts#L119-L165
[v3-app-tsx-l826-l836]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/desktop/ui/src/app/App.tsx#L826-L836
[v3-serviceagentworkspace-tsx-l1107-l1118]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/desktop/ui/src/app/ServiceAgentWorkspace.tsx#L1107-L1118
