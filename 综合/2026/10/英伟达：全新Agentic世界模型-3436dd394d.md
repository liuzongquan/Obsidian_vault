---
title: "英伟达：全新Agentic世界模型"
source: "PaperAgent"
category: "综合"
score: 80
published: "2026-10-25T10:29:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512983&idx=2&sn=c228c6123a1cf9ce0cbb50ba1f691830"
tags: ["AW-0", "世界动作模型", "机器人"]
---

# 英伟达：全新Agentic世界模型

UC Berkeley与NVIDIA提出AW-0世界动作模型，融合代码规划与视频预测，实现机器人边规划边执行。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512983&idx=2&sn=c228c6123a1cf9ce0cbb50ba1f691830)

## 内容

PaperAgent 2026-10-25 10:29 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f5dc17d4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBUZ4jxFHHv7VdjJRTvZznnu0YOexX0ibIUBFAadtnecicUyoCULiatDicUe8eXekiaxGNa6PILPICAx942peg9qpEgEkTbIAH7PEa4%2F0%3Fwx_fmt%3Djpeg)

把「**写代码**」塞进**世界动作模型（WAM）**，机器人学会了边规划边执行[从模型到Harness，港中文Agentic Robots全面综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512831&idx=2&sn=b34b41fa08f8cf466416fbdf9e8e412b&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=15978296&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBYtu3jvdyJSVcibeAVuuwrah4EFibSnlwarzBqRh2D9lXWcmwKZ1PJq8eOiaHgnicoYbiay9dnvDJAlJpCHI3kJ6ian9CgURO47F6cw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

UC Berkeley、NVIDIA最新**AW-0**，把这两条路线焊进同一个模型里：**世界动作模型（WAM）** 能预测未来画面、输出动作，有物理预见性；**Agentic** 系统擅长用代码做规划、调技能库。

![AW-0 总览](https://wechat2rss.bestblogs.dev/img-proxy/?k=e1d775e7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBc6A9HwfeYKHEboRic0keD7D2otPbnZYRbXgYutibCHRicANyIvpUcyzQxRSklXbIEb4cpqic3AKqHicJKDpwAZZL5fxDQktlSPib9c%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

AW-0 总览

## 一、架构：一个骨架，三位专家

AW-0 的核心是一个 Mixture-of-Transformers 骨架，里面住着三位各管一摊的「专家」：

![AW-0 架构](https://wechat2rss.bestblogs.dev/img-proxy/?k=d1a90192&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAibLynbE4e5O7yh6LnbWODraYmlEq0cge2uiaDawJ3TnRmkvQiaUviabY1LS9VGg6o5NdY8EEcNKU9wE5ic2q78oniavItxouDHWpdI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

AW-0 架构

* **代码专家**：基于预训练语言骨干，外接冻结的 Qwen3-VL ViT 看图，用 LLaDA 式掩码扩散生成技能程序；
* **视频专家**：从 Cosmos-Predict2.5 初始化的 video DiT，用连续流匹配预测未来画面；
* **动作专家**：action DiT，输出 64 维的连续动作块。

三者不是各干各的，而是在每一次去噪迭代里共同演化。

## 二、数据从哪来：会写代码的自动标注管线

训练这样一个模型，需要海量「视频 + 对齐程序」的标注，人工写显然不现实。AW-0 的解法是再派一支 Agent 队伍去标数据：

![自动标注管线](https://wechat2rss.bestblogs.dev/img-proxy/?k=f0750699&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDpxH5oo9nTqoZommqLGvkwueFEXicEHfuDqPEpOicuxAAWiaicoZ08MMfXwqfGA4227X5wYyCNUzWexcroF0gvLHbJBC4TAXMAbFM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

自动标注管线

1. 每个任务抽一条演示，由 Gemini 3.1 Pro 基于声明式原语 API 写出子任务级程序；
2. Claude Code（搭载 Claude Opus 4.8）担任协调者，把反复出现的套路蒸馏成可复用技能，冻结成技能库（YAM 机器人 23 个、第一视角人类数据 27 个，共 50 个）；
3. 标注剩余语料时，子任务的接触与运动模式能命中缓存就直接复用，命中不了才生成新标注并写回缓存。

## 三、仿真评测：RoboTwin 2.0 全面领先

在 RoboTwin 2.0 基准的 50 个任务上（每任务 50 次 rollout），AW-0 平均成功率 50.7%，位列第一：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=be2c1b39&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwC2eSVDYgTtQHbhDVEBxbfy6raVNSzCjuDPAiaibApOqcpFCAc1x8cryeibhtJ9Bs4oVLxz3rBlsiaGShUm99ZLc71DfM52eUUqj4s%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

两个细节值得注意：干净设定下 AW-0 拿到 80.8%，比最强 baseline WLA 高出 16 个百分点；而在视觉随机化设定下，混合执行模式把成功率从 20.6% 抬到 29.2%，反超所有 baseline——代码直接执行带来的鲁棒性，恰好补上了像素级分布外预测的短板。

![RoboTwin 2.0 平均分](https://wechat2rss.bestblogs.dev/img-proxy/?k=a8feaa90&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBmWV8MFAPtOQMx2kGmaFBVQg1cCboco87jvpBAKWuVic4icDLp1mtXJVvJVwL20N2JIyEGGw0IRRLwdVTBp6gUWg8V2s5Q5ibo9s%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

RoboTwin 2.0 平均分

## 四、真机评测：双臂与灵巧手两条战线

真机实验覆盖两个平台：平行夹爪的 YAM 双臂站，和 22 自由度 Sharpa 灵巧手的 Tianji–Sharpa 平台，各 4 个任务，每任务 3×16 次 rollout：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e65c95f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCRqFTMF6PZMBQZWv3iaJGiavneZiboibbdwB9jd4JmUq4XzUqssf1YBE6I6DPuicDdWdqHIwujLvM8m5WQ4ItVJqymcSspnTp5U5g8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

AW-0 总平均 71.1%，比最强 baseline 高出 25.1 分，且在全部 8 个任务上都是第一名。两条观察值得展开：

* **语言跟随与语义推理**：需要按指令选物的 Arrange Fruits（91.7%）和需要计数的 Flip Scoreboard（68.8%）上优势明显，说明代码规划确实把语义能力带进了世界动作模型；
* **灵巧操作**：在灵巧手平台上，baseline 普遍掉到二三十分，AW-0 仍拿到 63.4%——解魔方（Solve Cube）达到 72.1%，而最强的 baseline 只有 52.3%，技能程序对长程精细动作的拆解作用在这里体现得最直接。

# 五、消融：三个设计决策都被验证

**注意力顺序**：代码放在最前（C→V→A）效果最好——视频和动作生成全程都能读到语义计划，而不只是让代码对着视频做事后推理。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=49377725&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCNBWgPALEseHqOUPy1rpRNlMDOMcAUEkBhykUzOW7fJSPs0Z7SAWIkR3GicSZ0SDo8QBCeSI9aFmoyCAfCHeCH5gF0CgvOM1W0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**标注内容**：完整程序（带注释、带技能调用）在全部 8 个任务上优于无注释代码和自然语言子目标；去掉技能调用后，Deal Poker 从 58.3% 跌到 42.0%，证明可复用技能抽象本身有增量价值。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=19f2c620&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAVoOK3XL4eJkZ6fPnOlDpkHiauJclHw8ULXg1gjXDXqmm9icJiasVgTrSlIADUpUJb1Awib87iaPYHgrLQcox2y8SQxetl56VXEQicI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**生成范式**：联合去噪对自回归（AR）在 8 个任务中赢下 7 个，平均 71.1% 对 54.5%；同时推理延迟从 0.55 秒降到 0.23 秒（RTX 5090），提速 2.39 倍——相比不带代码专家的 0.19 秒，只多花 0.04 秒就换来全线性能提升。

![性能与推理延迟](https://wechat2rss.bestblogs.dev/img-proxy/?k=747fe3c2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCiafr3QLktn1picuAD11BfV5r3HQZoDDWJZxeicFbc3g6j7Twpianpv1xU7PzhKm3FceHHbSib6xFkNPFibZjBjmQpWkLdYa8IAKTXU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

性能与推理延迟

```
https://arxiv.org/pdf/2610.30136  
https://agentic-wam.github.io/
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=72f3f038&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247512983%26idx%3D2%26sn%3Dc228c6123a1cf9ce0cbb50ba1f691830)
