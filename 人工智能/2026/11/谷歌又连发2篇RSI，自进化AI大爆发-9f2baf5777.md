---
title: "谷歌又连发2篇RSI，自进化AI大爆发"
source: "PaperAgent"
category: "人工智能"
score: 80
published: "2026-11-28T10:47:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514026&idx=1&sn=0d2a7072d304cb52f6a0d96483bf5ff3"
tags: ["SIM", "GUARD", "递归自我改进"]
---

# 谷歌又连发2篇RSI，自进化AI大爆发

解读谷歌11月两篇RSI论文：SIM给优化器加自我改进记忆以跨任务复用harness，GUARD防止持续自改退化。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514026&idx=1&sn=0d2a7072d304cb52f6a0d96483bf5ff3)

## 内容

PaperAgent 2026-11-28 10:47 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cbf1d406&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwB9ssRzkfMTumLgNoD6dD4KYJEjfJhYcgECG9odPSliazmxT7l6wTe98C1vR6JLAdSwrhLHFx7n0LvERMZyUH3W3LyyiagK0ruq8%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

继Evo²与Dream-RSI之后，就在11月，**谷歌**连续放出**两篇RSI**（Recursive Self-Improvement ）：**SIM** 研究如何让Agent记住自我改进的经验，**GUARD** 研究如何让持续自改不退化。[Loop的风又吹到了世界模型，清华Loop4D炸场](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514006&idx=2&sn=8dd143481eb536a6d13a00ab0f011472&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=827e61cc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBrO0ypYPhKuUFVJ9bwtFHjINjd3mDERhu9GCv0eoXviaEia4IZgyqg1P9PPlibLDj41yyRdEVkp6ArMzYZL0WcHnNibGicnuVvLRB8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## SIM：能否长期、可靠地改的Harness

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7fc9f68b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDWWPJ0jn8URFBqA8ZibblLRy1ZUOV9bJhphqxT4OsoibG9Qk7ImVhevlpld2RfibEDJMuGXkrtaDVojeClHKSibJQOlm79KLxQzV8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

过去谈自我改进，很容易想到训练新权重。这里的路径更轻量：**冻结大模型，让优化器反复修改它外面的运行系统Harness**。

但旧方法通常只交付最终 harness。换一批任务或换一个模型后，后人能看到代码，却不知道每次修改为什么发生、原本想修什么、最终有没有奏效。

![Figure 1。直接迁移只带走 harness，CRSI 还携带自我改进记忆](https://wechat2rss.bestblogs.dev/img-proxy/?k=c9e19a56&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwD9wFLey1r9PBKJBQjePdVnM5lcjKP8TaapWXzsnpcESicWlGVcnAR0Jt737kC2GTXcbgh1aniacsLeubPqD9BaUCTw1PRbbnEvU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 1。直接迁移只带走 harness，CRSI 还携带自我改进记忆

SIM 论文把这个新场景定义为 **CRSI**：保留可执行的 harness，在跨数据集或跨模型后继续优化。问题也随之改变，不再是从零搜索，而是如何判断旧机制该保留、修订还是删除。

SIM 的关键不是再给任务执行者加记忆，而是**给负责改 harness 的优化器加记忆**。

![Figure 2。记忆同时参与候选生成与选择，留出集仍在优化闭环之外](https://wechat2rss.bestblogs.dev/img-proxy/?k=8df3b45d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDjTbh5N9Ypa9ichODb4YBvfHxsbgEX9Lbg1s5Hux7I1vgFicmAQJGuibP9CXUn5Mr4icFMBErf3eFj8n8JNkqOia2YibrNlQ6bGiarBw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 2。记忆同时参与候选生成与选择，留出集仍在优化闭环之外

每条记忆围绕一个反复出现的根因组织，记录四类信息：

* **问题与修改理由**：为什么动这里。
* **预测与实际结果**：原以为会修好什么，后来发生了什么。
* **评估上下文**：对应哪个模型、基准与轮次。
* **后续尝试**：新证据继续追加，失败和回退也保留。

提案器与选择器都能读取这份档案，再决定保留、修订、替换或移除旧编辑。于是，迁移的不再只是一份答案，而是**答案背后的因果链条**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5d378259&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDiburiao9yUdZtHp4ZrDnRG4mFDx9CmzicibBKTiaSc8uibwkEBybiayCHBEqgsapUjHYicIibFG4PnOckVLlJXrTLm6FGZZ5exoWl1HKA%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

实验先说明直接继承并不可靠。Opus 上演化出的 harness 转到 Gemini 后，在工作区任务上从 68.41 起步；只带 harness 继续优化到 73.42，**带完整 SIM 则达到 84.75**。

![Figure 4：跨模型结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=960bbcac&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBgQtmU0PmoQVw2xu3ibDgZhZWhnajLZ4ZHzSQEGW6T4pZ3q8O9HTpmJ6RxcYZNpHMGUe8hCzFj4NfV6UrqTenDDdmsZAlW6Wpw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 4：跨模型结果

更完整的结果也很有信息量：

* 六个跨数据集设置中，Full SIM 最终分数全部最高，比无记忆继承高 **2.43–4.35 分**。
* 四个 Opus 到 Gemini 的跨模型设置中，Full SIM 同样全部最高，领先无记忆继承 **3.60–11.33 分**。
* 十组独立编码实验里，SIM 在九组占优，平均高 **2.36 分**，配对检验 p=0.003。

![Figure 4：跨数据结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=536ce007&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDPsgUBicNFsSB2iaUrgQAkoT875E8uatgqCyMZzJJtgm6ZDAgRqabOQOV7nrT5GnwNJ2B9JiavO9CxMRBibG5qZ0qDmCvLma7wjpA%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 4：跨数据结果

这说明只记住根因还不够。**旧方案为什么有效、在哪里失效，决定了它能否被改出新价值。**

![Table 3：组相同起点、相同预算的配对继续优化。](https://wechat2rss.bestblogs.dev/img-proxy/?k=7bd31cbf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwA1Zrozkko77gfbannQ7oO84IbVG3cg6br42mqibFdXGzU4zVlib2fq6nzGGdJOib4oeDmwfZIb2tFFh1CBDl4ibajLY4bWpYEeYqQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Table 3：组相同起点、相同预算的配对继续优化。

## GUARD：会改还不够，必须防止越改越差

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a6baa858&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCLEsBcHMOJYicDBdo9icmq7PeJjqZ7hXiciaw8XwwIbMFp62T2g22eNDDANG6iaKTbbl6BQVO9mfoD3zS2OhtNhPeN1Yvacr4KG2k4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

SIM 解决经验如何带下去，GUARD 则追问另一件事：**外部系统Harness在被根据经验调整时，没有外部评分器情况下，怎样避免新编辑破坏旧能力？**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1b76b3f7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBI8fvZnWtu9ya8WD1YNJuAKv12ibkBEkd1QEja4tIiaibxib9vNQlx4HjjBsf7vhLjPPbsG1uTsut22UvJ8oFKiaxOSUJgicOxwHS2Q%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

普通总分分不清两件事：一直不会的能力缺口，与刚刚被改坏的能力。GUARD 把更新拆成四步：

1. **自检**：执行前把任务拆成原子检查项，执行后逐项核查轨迹。
2. **定向遗憾**：分别计算新增伤害与剩余缺口，优先修复新退化，同时锁定已掌握规则。
3. **候选竞争**：多个候选在同一批任务上比较，不训练价值网络，也不做梯度更新。
4. **Soft-HURT 闸门**：只有净收益超过造成的伤害才接受更新；局部误伤则用条件前置缩小规则范围，拒绝记录防止重蹈覆辙。

![Figure 2。适应阶段持续审查与筛选，测试阶段恢复单路执行](https://wechat2rss.bestblogs.dev/img-proxy/?k=1137f3c5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBnNeicThKJeCumlR5utPhxLOfzKOQpINdhCfFX5faycQFSicmA2px1cicKbYWwo16onex1GRnVzOaIacPCYaQqTKsuty3bDHibEibk%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 2。适应阶段持续审查与筛选，测试阶段恢复单路执行

部署时，候选池、自检与闸门全部关闭，**只保留一个冻结 harness 单次运行**。

在 EvoHarnessBench 的统一 Gemini 4 托管比较中，论文报告的最终 GUARD 配置准确率为 **80.80**%，基础智能体为 71.91%；每任务 token 从 131,032 降到 59,651，减少 **54.5**%。

![GUARD论文Table 2：EvoHarnessBench结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=0c3a5caa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwB1iaBrUyHDKcDMurke15fu01rgdI0J2MQcGPJlfR8LQvMHZcmCppibcZ8v68pRD6PftInrohBKeANDyyIzW72XIiceVxXcVeDMW0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

GUARD论文Table 2：EvoHarnessBench结果

更关键的是持续漂移测试。四类任务流、十二次阶段切换中，GUARD 的最终均值为 \*\*73.22%\*\*，相对起点提升 3.30 个百分点；阶段均值下降次数为 **0/12**，后验遗忘为 0.00 个百分点。

**它不是只找到一次更好的提示词，而是在任务变化时仍守住旧能力。**

![GUARD论文Figure 5：持续漂移结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=82a76b77&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCVIuSfGWZ4pVBVq17pBjhB59iapTAE20vjpkjBlu9DFLRekUzAFIXlaicI9vX5U46r3HnM6WslwGmLehHSsDegJoSeicRC6nTbKY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

GUARD论文Figure 5：持续漂移结果

## 最后：自进化开始形成工程闭环

Google两篇论文组合方向非常清楚：**SIM 负责让经验跨环境积累，GUARD 负责让每次更新经过回归审查。**

一个更完整的自进化智能体，因此需要三层能力：

* **会学习**：从轨迹中提出新编辑。
* **会记忆**：知道旧编辑为何存在、是否有效。
* **会拒绝**：收益不够或伤害过大时，允许不更新。

![持续自进化不只要向上，还要避免振荡与遗忘](https://wechat2rss.bestblogs.dev/img-proxy/?k=61a6aa49&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAHdM8e3kWDkiaCHm5dlkhU2ZWsTQ4nYGFvMJqdLwA6x5rkdPia4rsEsrziaOIcgq6xmsqLUzx0SuODficUIgKfiaJaUVUzH1vVibU7w%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

持续自进化不只要向上，还要避免振荡与遗忘

```
Self-Improvement Memory Enables Continual Recursive Self-Improvement  
arXiv:2611.18856v1，2026-11-13  
GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance  
arXiv:2611.23476v1，2026-11-17
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=3eb416cd&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247514026%26idx%3D1%26sn%3D0d2a7072d304cb52f6a0d96483bf5ff3)
