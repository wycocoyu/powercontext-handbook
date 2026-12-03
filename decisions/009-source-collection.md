# 009　谁能把采集目标指派给设备，谁能提交进度

Server 保存某个 Scope 要采集的目标。设备 runner 注册后，主动向 Server 拉取分给自己的目标，在设备上运行插件。这样设备只需向外连接，插件可以使用设备本地的访问条件。早期独立管理服务曾自行管理采集实例。后来的 RFC 将目标集中管理，实施 PR 才接通内置和设备两种 runner。[PR #2210（MERGED） · 早期实例与同步范围][pr-2210-r5698865395] [PR #2617（MERGED） · 中央目标与注册主体][pr-2617-c6924189335] [PR #2639（MERGED） · 实施复核][pr-2639-r5935824786]

## 谁能动设备目标

| 动作 | Server 核对什么 |
| --- | --- |
| 新增、改参数、重新启用 | 具备该 Scope 的 `scope.contribute`，且为设备注册主体或有 `server.admin`。显示名相同不能代替注册身份。 |
| 停用或删除 | Scope 写者可以停止设备往自己的 Scope 采集。 |
| 转移目标 | 按在目的 runner 新增目标的条件核对。从内置 `server` 转出还需 `server.admin`。 |
| 管理内置 runner 的目标 | 新增、修改、停用和删除均需 `server.admin`，因为采集使用 Server 环境。 |

设备同步、提交观察和检查点时，Server 还要核对设备的注册主体与目标 Scope 的写权限。委派规则回答的是谁能让某台设备开始做事。若只需停止本 Scope 的采集，Scope 写者自己就能办到。[PR #2617（MERGED） · 委派与停止][pr-2617-d4598968528] [固定版本的权限表][src-source-plugins-l19]

## 一次采集分两次提交

```mermaid
sequenceDiagram
    participant R as 设备 runner
    participant S as 中央 Server
    Note over S: 按权限配置目标并指派设备
    R->>S: 主动拉取分给自己的目标
    S-->>R: 目标、配置版本与旧检查点
    Note over R: 在设备上调用插件采集
    R->>S: 提交采集到的观察
    S->>S: 按来源身份去重并保存 Source
    S-->>R: 观察已接受
    R->>S: 用采集时的版本和旧检查点报进度
    S->>S: 在同一事务核对归属并写检查点与状态
    S-->>R: 提交成功或拒绝过时进度
```

假设观察已入库，管理员此时把目标转给另一台设备，旧 runner 才第一次报进度。已收的 Source 仍可读。旧 runner 不能创建检查点，也不能把改派后目标的状态写成采集成功。转移默认保留已有检查点，显式要求重置才从头采集。重复采到同一观察时，Server 按来源身份去重。删除目标也保留已收的 Source。[转移与重置][src-source-plugins-l139] [PR #2617（MERGED） · 分开接受观察与进度][pr-2617-c6924189335] [删除目标与检查点][src-source-collection-l583]

进度事务锁住目标行，核对目标仍存在、已启用、仍归该 runner，且配置版本与采集时一致。旧检查点也须匹配，检查点和目标状态一起提交或回滚。首次插入以及请求缺少可选元数据都要经过这些检查。原评审用真实 HTTP Server 和 SQLite 并发修改目标，在 `d51cbd46` 复核通过。该轮只验了 SQLite。[PR #2639（MERGED） · 分开提交留下的窗口][pr-2639-d4570666314] [PR #2639（MERGED） · 并发与回滚复核][pr-2639-r5935824786] [提交事务中的目标与注册身份检查][src-source-collection-l516]

[pr-2210-r5698865395]: https://github.com/oceanbase/powercontext/pull/2210#pullrequestreview-5698865395
[pr-2617-c6924189335]: https://github.com/oceanbase/powercontext/pull/2617#issuecomment-6924189335
[pr-2639-r5935824786]: https://github.com/oceanbase/powercontext/pull/2639#pullrequestreview-5935824786
[pr-2617-d4598968528]: https://github.com/oceanbase/powercontext/pull/2617#discussion_r4598968528
[src-source-plugins-l19]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/workflows/source-plugins.md#L19-L36
[src-source-plugins-l139]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/docs/zh/docs/workflows/source-plugins.md#L139-L145
[src-source-collection-l583]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/builtin/persistence/source_collection.py#L583-L600
[pr-2639-d4570666314]: https://github.com/oceanbase/powercontext/pull/2639#discussion_r4570666314
[src-source-collection-l516]: https://github.com/oceanbase/powercontext/blob/07f419041a7a3a53d9671e44f1bb74069c19e38c/src/powercontext/builtin/persistence/source_collection.py#L516-L575
