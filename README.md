# PowerContext Handbook

> 状态：已建仓规划中 —— 后续通过回溯 `oceanbase/powercontext` 历史 Issue 与 PR 进行提炼填充。

## 目标与定位

本仓库用于沉淀 [`oceanbase/powercontext`](https://github.com/oceanbase/powercontext) 的工程与领域共识手册。

虽然 `powercontext` 仓库内已有 `AGENTS.md` 和 `REVIEW.md` 等静态基线文件，但团队在日常研发中真正执行的评审尺度、高频打回原因、编码习惯以及业务与架构权衡，大量散落在历史 GitHub Issue、PR 正文、代码行内 Review 评论和普通讨论区中。

本手册的目标就是把这些隐性共识系统性提炼出来，形成可供人类开发者与 AI Agent 直接检索、对齐且可溯源的参考标准。

## 计划实施路径

1. **历史巡检**：批量拉取 `oceanbase/powercontext` 过往的 Issue 与 PR（含正文、行内 Review 线程与评论）。
2. **清洗与聚类**：剔除机器通知和模板噪音，按三个维度归类：
   - 编码规范与工程惯用法
   - PR 评审真实尺度（阻塞缺陷 vs 非阻塞设计建议）
   - 业务边界与架构决策脉络
3. **差异对照**：与现有 `REVIEW.md` 和 `AGENTS.md` 逐项比对，补齐文档未覆盖的隐性约定。
4. **结构化落盘**：按模块输出手册正文，每条规范和决策尽量附带原始 Issue/PR 编号作为依据。

## 拟定目录结构

```text
powercontext-handbook/
├── README.md        # 总览、目标与实施路线图
├── domain/          # 领域术语、系统职责图与模块边界
├── decisions/       # 从历史讨论中提炼的架构决策记录（ADR）
├── rules/           # 工程、测试与各语言开发规范
└── review/          # 真实 PR 评审准则与高频踩坑项
```

## 使用原则

手册记录的是基于历史真实讨论提炼出的共识基线，仅供参考。若与当前仓库真实代码现状或维护者最新明确决策冲突，以代码现状和最新决策为准。

## 待办事项（晚点实施）

- [ ] 确定首轮拉取范围（例如先覆盖近 6 个月带人工 Review 的已合入 PR 与高讨论 Issue，还是全量拉取）。
- [ ] 运行脚本批量抓取 `oceanbase/powercontext` 的 Issue/PR 正文与评论数据。
- [ ] 生成 `domain/`、`decisions/`、`rules/`、`review/` 初稿并附上原单号溯源。
