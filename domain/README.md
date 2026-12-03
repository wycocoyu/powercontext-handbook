# 领域知识总览

PowerContext 保存证据和可复用的工作结果，让下一次会话能按权限找回具体版本。理解系统时，先问**这件事由谁亲自观察、在哪里留下可回读的记录**。宿主知道自己打开了哪扇窗口，Core 能解释选中了哪些修订，持久层才能确认写入是否提交。[上下文架构][src-architecture] [Core 协议与组合][src-core-protocol]

```mermaid
flowchart LR
    Host["代理宿主与集成"] -->|采集、准备、交接| API["Server 的 HTTP / MCP"]
    Desktop["桌面端"] -->|公开接口| API
    Desktop -.->|接入后的设计职责| Ops["独立 Ops"]
    Ops -->|管理本机服务| Server["Server 进程与运行时"]
    Runner["设备 runner"] -->|主动拉取采集目标| API
    API --> Server
    Server --> Core["Core 协议与内置领域服务"]
    Core -->|证据、修订、决定| DB["SQLite / seekDB / OceanBase"]
    Core -->|从同一批证据派生| View["检索投影与准备回执"]
    Web["知识库页面"] -->|宿主桥接| API
    Server -->|调度与授权| Plugin["插件宿主与专属存储"]
    Host -->|可选模型通道| GW["Rust Gateway"]
    GW -->|发送前、释放前取裁决| API
    GW -->|发送已准入的载荷| Model["上游模型"]
```

虚线表示接入 Ops 后由 Desktop 展示计划、请用户确认的设计职责。固定版安装弹窗只在模拟预览启用。[桌面实际入口](../decisions/007-desktop-ops.md#固定版本的界面接通了哪些操作) 设备 runner 向 Server 发起连接。目标和进度由中央 Server 管理。[采集时序与提交条件](../decisions/009-source-collection.md)

图中的持久层列出可选后端。检索投影可持久化并重建，准备回执则来自一次请求。Gateway 只在经过它的模型通道上执行裁决。本机 Ops 即使无法连接 Server 的 HTTP 接口，仍可检查服务注册。[Gateway 执行边界][src-gateway-readme] [本机 Ops 目标与进程][src-local-server-ops] [知识库页面与宿主][src-knowledge-base-readme]

| 你想回答的问题 | 入口 |
| --- | --- |
| 已采集、已生成、已获批、已交付分别留下什么记录？同名的 flush 会做什么？ | [核心概念与状态不变量](glossary-and-concepts.md) |
| 出现问题该查哪个模块？哪些边界已实现，哪些还是开放建议？ | [系统职责、所有权与架构债务](system-boundaries.md) |
| 想知道为何选择这些语义，以及被放弃的替代办法 | [决策记录](../decisions/README.md) |

[src-architecture]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/workflows/architecture.md
[src-core-protocol]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/development/core-protocol.md
[src-gateway-readme]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/gateway/README.md
[src-local-server-ops]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/operate/local-server-ops.md
[src-knowledge-base-readme]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/frontend/knowledge-base/README.md
