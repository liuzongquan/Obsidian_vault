---
title: "清华SkillCycle：让Skill与Agent共同进化"
source: "PaperAgent"
category: "综合"
score: 78
published: "2026-11-26T10:52:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513974&idx=2&sn=225651ae34fda7d539b5ac27cdaeb04c"
tags: ["SkillCycle", "技能内化", "ALFWorld"]
---

# 清华SkillCycle：让Skill与Agent共同进化

清华提出SkillCycle，交替进行技能内化与技能库修订，在ALFWorld清洗番茄任务中8步完成。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513974&idx=2&sn=225651ae34fda7d539b5ac27cdaeb04c)

## 内容

PaperAgent 2026-11-26 10:52 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6a417671&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDmguPT9pV1Orw5cKnNx3qbYic7VtcTUv3dAnNcnZNjV1NumNgyUjfCH8JJ24UPdBD0XsqsYWicXLjayb6R4yeq98xudgBmmbBR0%2F0%3Fwx_fmt%3Djpeg)

智能体可以把外部技能学进参数，但学会之后，旧技能还有用吗？SkillCycle 给出的答案是：**策略与技能库必须共同进化**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b5499db&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwB7Otz4sqxjca6rNgKxdAfbEIfJQy95MlgeBTJXjSqL3m2N3fdibHbxsibNayWqeFd9gdgu21vkib9yCPxXto73qZYcoPA9FuxhNQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## 一、问题不是技能不够，而是技能会过期

现有路线通常停在两端：

* **技能增强**：运行时检索技能并放入上下文，能力提升依赖外部指导。
* **技能内化**：通过蒸馏把技能转入参数，降低推理时的检索依赖。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=765dd350&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwArpDRzS2PIaWQXsiavibj4wMsRB729YceVjTTGuETIGutjpGksCicgsAmyZSdatKtRej7TyibrGgYgbbD8REZzyNTSX4T9uL1K0W0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

*图1：SkillCycle 将技能内化与技能库修订连接成闭环。*

但模型变强后，旧规则可能变得冗余、误导，或无法覆盖新状态。**真正需要维护的不是技能数量，而是技能与当前能力的匹配度。**

## 二、核心方法：训练策略，也修订老师

SkillCycle 每轮交替执行两个阶段：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5bde2cc8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAolAJ9IyHKu3ktnTCoHDVRPNicKEic1QeLgFtic1OzOI5FLGBbc4va4BC1hribHGLPEVIw3T6Cic63Ebq6uwI5HCulrhNR6sJOiceLs%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

*图2：状态路由、策略学习、证据修订和配对验证组成完整循环。*

1. **技能内化**：冻结技能库和路由器。Teacher 与 Student 共享参数，前者能看到技能，后者不能；系统利用词元概率差和环境奖励训练无技能 Student。
2. **技能修订**：冻结策略，利用蒸馏差异、路由记录和成败轨迹定位问题，对规则执行保留、改写、删除或新增。

候选修改不能直接进入技能库，还要依次通过**单规则配对验证与整库验证**。因此，蒸馏反馈有了第二重用途：既监督学习，也诊断监督材料本身。

## 三、一个清洗番茄任务看懂路由价值

在 ALFWorld 案例中，无技能模型反复取放番茄，**30步后仍失败**；同一模型接入 SkillCycle 的路由技能后，**8步完成任务**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=92d482bd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBqtsMzc9DDrJrGQbZ9icsbXpVaic97hI2sXfdtxLDHnzics3NUJicHgcx2RppoI6VJjq6sJiad5kqicib95iaWwlnq7a66B99x08qic1j8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

*图3：基础模型与 SkillCycle 路由执行的任务轨迹对比。*

关键并非提示词更长，而是技能随状态切换：发现番茄、拿起番茄、完成清洗、放置番茄，各阶段调用不同规则。

不过，这张图展示的是技能条件下的执行效果，**不能单独证明技能已经内化**；内化效果仍要看无技能 Student 的实验。

## 四、实验结果：持续修订优于一次性刷新

WebShop 上，3B 无技能 Student 取得 **74.74%成功率与88.37分**，超过 OPID 的74.20%与85.00分。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=db32199b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwB2JD2gkGR3e0FYuFz0aNj48kp1AfpQkbalLic4kPib4icWARkppzzHxJTvLB3wMIM2gML8FwAuicDJTng50ETj6pWIJuxKibVq68uE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

*表2：静态、单次刷新与持续修订的第3轮对照结果。*

更关键的是第3轮消融：

* 相比静态技能库，ALFWorld 与 WebShop 的 Student 成功率分别提升 **4.95和11.46个百分点**。
* 相比只刷新一次，继续提升 **1.26和1.82个百分点**。
* ALFWorld 上，静态技能库落后于纯结果强化学习 GiGPO，修订机制追回了大部分差距。

**一次修库贡献主要增益，持续修订则带来进一步收益。**这支持按学习阶段重新分配修库预算，而非训练前一次性整理技能。

## 最后

本文最值得借鉴的不是让大模型自动改规则，而是**把规则修改变成可拒绝的实验**。ALFWorld-3B 的10个候选操作中仅2个被接受；一项冷却搜索改写虽带来3次转成功，也因造成6次转失败而被拒绝。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ebbc7eac&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDcWFHViaHoqeohSjuUG1xCV1L3mjb5ibkF8m6IyueB16ibhptaVgm0C2bibSCA4DTC3OB4aK7xZV6rNe3icSH5TibWicnoKVYZZ6M3icI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

*表4：候选操作需依据配对收益与损失决定接受或拒绝。*

**SkillCycle 的本质，是把技能库从静态知识仓库变成可训练、可验证、可回滚的记忆系统。**对于 Agent Skills 工程，这比无限积累提示词更接近长期能力进化的关键。

```
SkillCycle: Evolving Skills through Internalization  
arXiv:2610.09430v1
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=49430391&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247513974%26idx%3D2%26sn%3D225651ae34fda7d539b5ac27cdaeb04c)
