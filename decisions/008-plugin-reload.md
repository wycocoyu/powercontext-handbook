# 008　插件按已验证的目录快照切换版本

## 决策背景

最初加载插件要重启 Server。集中部署希望在线更新插件、升级插件自己的数据，并让客户端发现其 HTTP 路由和 MCP 工具。直接从部署目录重新导入实现很简短，但一个仍在处理中的旧请求可能读到新版文件，不同 Server 进程也可能提前清掉对方还在用的版本。这里需要明确“这个请求用的是哪一版”。[PR #2579（MERGED）][pr-2579] [PR #2638（MERGED） · 跨进程快照占用][pr-2638-d4570664086] [PR #2638（MERGED） · 在途调用读到新版][pr-2638-d4579642799]

## 从目录变化到版本切换

两轮扫描摘要一致且有变化，才复制只读快照。新版检查、宿主启动与注册准备成功后切换。连续两轮找不到目录才移除。目录可用链接切换，内部链接须落在插件内。每个 Server 持锁保护在用快照。12-05，.pluginignore 列出的顶层条目不进摘要或快照，文件本身参与版本。被忽略的运行依赖也无法从快照使用。 [PR #3015（MERGED） · 12-05 增量][v3-pr-3015] [快照包含范围][v3-plugins-md-l518-l526] [PR #2638（MERGED）][pr-2638] [PR #2638（MERGED） · 注册失败保留旧版][pr-2638-d4570664089]

## 评审怎样划界

frf12 复查时，真实 Server 上跨版本读文件的问题已修。遇到循环链接的坏插件也只能使自己加载失败，不能连带正常插件或 Server。另一组复现针对插件 OpenAPI 的嵌套模型、同名组件及引用归属，必须从 Server 对外返回的契约查。相同评审把 MCP 工具与保留参数的命名说明交给教程，明确这两条意见无需另改框架。[PR #2638（MERGED） · 循环链接隔离复核][pr-2638-d4582578921] [PR #2638（MERGED） · 模型引用复核][pr-2638-d4582578667] [PR #2638（MERGED） · 框架修改与教程建议][pr-2638-r5912190507]

## 已修订的例外

合入后的 RFC 按运行行为校正过。单个请求超时只取消该请求并返回 504。心跳消失才到终止宿主的级别，届时仍在处理的请求返回 503。直接显示或检索插件内容遇到不可用会失败，但准备上下文允许省略该插件片段，其他片段仍可用，回执记录原因。插件负责让索引片段与已提交 Artifact 内容一致，可复用现有读接口。维护者分别用真实插件宿主核对超时顺序、审查已提交内容的读取边界。[PR #2659（MERGED） · 真实宿主的超时顺序][pr-2659-r5910450361] [PR #2659（MERGED） · 索引一致性归属][pr-2659-r5911716595] [PR #2659（MERGED）][pr-2659]

[pr-2579]: https://github.com/oceanbase/powercontext/pull/2579
[pr-2638-d4570664086]: https://github.com/oceanbase/powercontext/pull/2638#discussion_r4570664086
[pr-2638-d4579642799]: https://github.com/oceanbase/powercontext/pull/2638#discussion_r4579642799
[pr-2638]: https://github.com/oceanbase/powercontext/pull/2638
[pr-2638-d4570664089]: https://github.com/oceanbase/powercontext/pull/2638#discussion_r4570664089
[pr-2638-d4582578921]: https://github.com/oceanbase/powercontext/pull/2638#discussion_r4582578921
[pr-2638-d4582578667]: https://github.com/oceanbase/powercontext/pull/2638#discussion_r4582578667
[pr-2638-r5912190507]: https://github.com/oceanbase/powercontext/pull/2638#pullrequestreview-5912190507 "frf12 · No framework changes or additional validation are requested for those two points."
[pr-2659-r5910450361]: https://github.com/oceanbase/powercontext/pull/2659#pullrequestreview-5910450361
[pr-2659-r5911716595]: https://github.com/oceanbase/powercontext/pull/2659#pullrequestreview-5911716595
[pr-2659]: https://github.com/oceanbase/powercontext/pull/2659
[v3-pr-3015]: https://github.com/oceanbase/powercontext/pull/3015
[v3-plugins-md-l518-l526]: https://github.com/oceanbase/powercontext/blob/bb7cedf2d1dc5d0e83b1e9cc04f7e6ee2e0d682c/docs/en/docs/develop/plugins.md#L518-L526
