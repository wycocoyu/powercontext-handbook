# 006　长会话换窗沿用 Handoff，接收方核验后再继续

## 决策背景

长会话会积累过时假设，宿主也可能压缩掉下一步工作所需的证据。设计者比较过压缩整段历史、新增 Notes 类型和自动生成 Memory。已有 Handoff 能交付明确的当前工作、出处和下一步，并允许接收方核验。换窗可以复用这套语义。PsiACE 支持沿用 Handoff，要求 RFC 集中回答“谁开新窗、送不进去怎么恢复”。[PR #1783（MERGED）](https://github.com/oceanbase/powercontext/pull/1783) [PR #1783（MERGED） · 聚焦换窗与恢复](https://github.com/oceanbase/powercontext/pull/1783#pullrequestreview-5467504574)

## 拍板后的责任顺序

1. 宿主根据可获得的上下文或压缩信号决定是否建议换窗。`rollover_reasons` 记录调用方的判断，只进入准备过程。它不改变已提交 Handoff 的内容身份，也不授予提交或执行权限。生成器只能看见送进来的证据，仅存在于当前会话中的工作状态须显式提供。[PR #1783（MERGED） · 换窗触发归属](https://github.com/oceanbase/powercontext/pull/1783#discussion_r4228042792 "PsiACE · Rollover reasons record a caller's decision") [PR #1783（MERGED） · 生成器可见的证据](https://github.com/oceanbase/powercontext/pull/1783#discussion_r4237471931)
2. 在原会话准备并检查 Handoff，按需提交。宿主打开或重置新会话，绑定原 Scope，交付精确的准备值或已提交修订。若用 `latest` 选择，也只在原 Scope 内解析为具体对象。[PR #1783（MERGED） · 新窗交付顺序](https://github.com/oceanbase/powercontext/pull/1783#discussion_r4237471119)
3. 接收方重查精确对象、可读证据、现场状态、可用能力和授权，记录接收回执，再依据当前请求继续。窗开了、值送达了，都还不能推断接收方已经接受。跨端验收特意不给接收方原始会话记录。[PR #1783（MERGED） · 接收与恢复](https://github.com/oceanbase/powercontext/pull/1783#discussion_r4237471930) [Issue #1358（CLOSED）](https://github.com/oceanbase/powercontext/issues/1358)

## 失败后从哪里恢复

在接收确认前保留可用的原会话。已提交对象可从原 Scope 历史按精确修订重试。只有准备值且传递载体丢失时，回到仍可用的原会话重新准备。宿主缺信号时不能把 `rollover_reasons` 当作探测器。这个设计允许不同宿主采用不同换窗方式，也给旧调用保留了缺省空列表的行为。[PR #1783（MERGED） · 接收与恢复](https://github.com/oceanbase/powercontext/pull/1783#discussion_r4237471930) [PR #1783（MERGED）](https://github.com/oceanbase/powercontext/pull/1783)

## 哪些跨端工作最终要做

评审最初把几个宿主的参数传播列为后续工作，后来 Pi、OpenCode、DSH、Hermes 实际在同一 PR 增加了准备和激活参数的校验。DSH 的参数描述语言不接受数组 `maxItems`，直接照搬会让插件装载失败，需在宿主支持的位置执行约束。这段过程保留了“哪些端承诺了参数”和“各端怎样兑现”两个不同的问题。[PR #1783（MERGED） · 原拟拆单](https://github.com/oceanbase/powercontext/pull/1783#discussion_r4240105970) [PR #1783（MERGED） · 四个宿主接入](https://github.com/oceanbase/powercontext/pull/1783#discussion_r4244931490) [PR #1783（MERGED） · DSH 加载差异](https://github.com/oceanbase/powercontext/pull/1783#discussion_r4245008880)
