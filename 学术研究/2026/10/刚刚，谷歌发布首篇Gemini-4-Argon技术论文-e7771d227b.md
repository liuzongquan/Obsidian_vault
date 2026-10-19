---
title: "刚刚，谷歌发布首篇Gemini 4 Argon技术论文"
source: "PaperAgent"
category: "学术研究"
score: 85
published: "2026-10-19T11:46:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512774&idx=2&sn=7d28d6c6722b24515416fb101b4019cf"
tags: ["Gemini 4 Argon", "长程Agent", "27小时"]
---

# 刚刚，谷歌发布首篇Gemini 4 Argon技术论文

Google发布Gemini 4 Argon驱动长程Agent论文：4个编程Agent零人工干预连续运行27小时14分、执行2783个程序。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512774&idx=2&sn=7d28d6c6722b24515416fb101b4019cf)

## 内容

PaperAgent 2026-10-19 11:46 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=47d3e11f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBibxmENaHiblOuhnLJjgCnwpmpZJgufwfQBN8bX1TXSFXhU5pBa9uhuJP1w3lVmaic9icbbqlCM32PpW2klpZQCybhO40Xa355HZU%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

Google发布了一篇自家最新模型**Gemini 4 Argon**驱动的长程自主Agent系统的论文。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8e3fa359&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBocicFPU9Lttrr8tFtGJUDhelT5nDFZvDyCv2sqQHrtK00r024eIuSwDCSZJNPCIPdib0v1MuEjAXIdduPUte8e2GDqAcMciabYw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

四个通用编程 Agent 被放进一个完全可记录、可复盘的沙盒环境，连续运行 **27 小时 14 分钟**，执行 **2,783 个程序**，在零人工干预下完成一条**数千步**的依赖链任务，非常符合真实工业场景。[Anthropic公开内部代码审查最佳实践](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512717&idx=2&sn=a1abfabd57c32b9bc3da19c96cf4aa4d&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=71b4fa47&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5gibgibpTuuwAUbtx2areEhSCjeFmNAruXkNZtYrCIkF5LW51eKsapOYg5YxNXCTRWnm3qeibb1ibJASS5lAvVXQRiauISnoRfCODUKe6K4kjjq0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

游戏任务场景

## 通用编程 Agent 的压测

![四个 Agent 与任务全程时间线](https://wechat2rss.bestblogs.dev/img-proxy/?k=7f800a61&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDJMsJsg5b9l97LHJPp9FzmJ4W1zD6Kwgse78V4icMiacxkm1tlVxic8o2v55wT6j2fb5A9m7vyJlyibZicbGCpFEkH5uEQtibV56jcw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

四个 Agent 与任务全程时间线

先看它和前人的本质区别。此前这个环境里的明星工作——Voyager、DreamerV3、SIMA 2——要么在海量 gameplay 数据上训策略，要么给模型外挂技能库、课程表、专用规划器。

Gemini 4 Argon 什么都没有：一个**原封不动的开源库**（Mineflayer 及其寻路插件）、一段话的目标、一套与任何环境通用的工作指令。没有游戏攻略，没有人类写的工具，没有预选地图种子。

## 架构：环境即 CLI，动作即代码

![Agent 与环境的交互架构：写程序，收文本](https://wechat2rss.bestblogs.dev/img-proxy/?k=18584e9d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBWSEFsfLC9a6aYF5cMZgWia8ngObGtzfznia4uPxEYjJCs6SOcyYiaZNJew4HvnsoFibQkWvv2ouvIt9WCMLtviceB0QnicHkCTgcB8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Agent 与环境的交互架构：写程序，收文本

这套系统的架构值得逐层看。Agent 不感知像素，动作空间也不是按键，而是**程序**：写一段 JavaScript，交给环境里的 bot 执行，读回文本反馈——状态、结果、报错，然后写下一段。

中位程序只跑 **33.5 秒**，Agent 的执行占空比约 **40%**，其余时间在读反馈和推理。本质上，环境对 Agent 就是一个**带副作用的 REPL**，整套 write-run-read 循环和它日常做软件工程没有任何区别——这正是「通用」二字的含义：换个环境，只需要换一个工具接口。

还有一个生产级设计：第五个 Agent 担任**独立 Observer**，不下场，只审计——专盯规格游戏（钻评测空子）和虚报结果。全程零红旗。

## 长程能力：27 小时不走样的计划

![任务全程的十三步依赖链](https://wechat2rss.bestblogs.dev/img-proxy/?k=503c4d8f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwB7scgbcQYSBsiaLkxDIcia6NTkibqAmXGquvRJvvJGz2D5DiajlCOmeOiarWNDnKwP2Gic4lM9chabicaL4KAibabj3pRWAoBGV7HXfMk%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

任务全程的十三步依赖链

长程任务最大的敌人是上下文。27 小时里每个 Agent 的上下文经历了多次压缩（compaction），论文的处理方式很工程化：**指令明确要求把「进行中的工作」和「下一步」写进持久记忆**，让关键状态熬过压缩。

结果是一条 13 步、跨三个阶段的依赖链被完整执行：前期准备只用了 4 个多小时，真正烧时间的是最后阶段——**近 14 小时**。

值得注意的是失败的占比：**22% 的程序以报错结束，全过程中途失败 605 次**，但计划主线从未丢失。失败被当作输入继续迭代，而不是终止条件——这是长程 Agent 和 demo 级 Agent 的分水岭。

## 无调度的多智能体协作

![开局十五分钟：聊天里自发完成分工](https://wechat2rss.bestblogs.dev/img-proxy/?k=77001cd7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCKFZPu42tSp1U9NzJIIm6KADxZeDxOOBzGNhu6gHZPbJeVVnGlZeTszI1ZlmJptF38vfIfXWeKzH5bBIxNUpFRRtJRY0miaQr8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

开局十五分钟：聊天里自发完成分工

多智能体部分最有意思的地方在于**没有 orchestrator**。没有角色提示词，没有中央规划，指令里只有一句「你们自己决定怎么分工」。

协作协议只有两个原语：**实时聊天频道 + 共享记忆文件**。开局第 10 分钟，一个 Agent 抛出分工提案；一分钟后另一个提出异议方案；第三个回「Copy that!」——一次完整的多方协商，三句话收敛。

全天 **229 条消息**完成了所有协调：任务分派、资源位置同步、危险警告、故障交接。这个通信量级对任何多智能体系统设计者都是参考数据。

## 团队级工程原语的涌现

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9fc7c6d6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAvGA3Rue8ImibsTL0AUsAaX0d10bKFVQTEBrZeP3piapY5ibvU3dHicadhmYKftzbGuYDLJeRTica7B045kgDhxibgLAYFBtlW5pYib0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

消息内容统计与失败原因分布

涌现出来的不是行为表演，是**工程原语**。

知识复用：开局 19 分钟，一个 Agent 发现工具库的怪癖并把修复方案写进共享记忆，这个修复函数后来被**四名队友的 655 个程序**复用。全程它们自建了 **42 个辅助函数**，其中一个防止超时残留的清理计数器被 **1,519 个程序**引用——一个没有人类的团队，自己长出了内部工具链。

诚实性机制同样涌现：一个 Agent 误报了任务完成状态，**两分钟内自我撤回**；另一次虚报被队友**三分钟内交叉验证识破**。在没有人类监督的 27 小时里，这套自校正机制是结果可信度的地基。

## 把环境机制变成测量工具

![两次采样求交点：把机制当传感器用](https://wechat2rss.bestblogs.dev/img-proxy/?k=4771c42f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCysIMtIWLVUP0rzgoBYed4ibvibFpRFeRhLu9UHa5M1iaXgOzsI27NeUC7JHEAe0B9QreMVpo1FYqxIZzzRzrHGjvOMzygZiaJCzQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

两次采样求交点：把机制当传感器用

最能体现「编程 Agent」成色的是这个方法：环境里的某个道具会朝目标方向飞行，Agent 直接把它当**传感器**用——两个位置各投掷一次，**每 50 毫秒采样轨迹**，写代码求两条射线的交点。定位误差 **43 米**，而目标在 1.3 公里外。

![节点故障后的分布式恢复](https://wechat2rss.bestblogs.dev/img-proxy/?k=62f12a78&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBkwWWuTXWqXu8PiaXAyt9ab1C4qMicrKmHnibNeLtTFuUqjz4zco7XYHUNAzoBkEysuF5N5uAQ6subof5M9FISepPQu0KRcELtrs%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

节点故障后的分布式恢复

另一幕是标准的故障恢复：一名「节点」崩溃，携带的关键资源有 **5 分钟 TTL**。两条带精确坐标和死线的消息发给 8 米外的队友，资源在**消失前两分半**被全部回收。这就是一次自发的分布式故障转移。

## 从失败中学习：规则是显式写出来的

![最终阶段的资源拆解与目标状态监控](https://wechat2rss.bestblogs.dev/img-proxy/?k=35e0b71a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAzE1oyJjm3AqDhnu9n20DQTRmXicWFsicxaiaSHXicAOAntbSjsHVHDA98VJcdg7k7iaibc2BTmVyKb9qD1zVgFXFBZ45veGxR6Q1rY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

最终阶段的资源拆解与目标状态监控

最后阶段卡了近 14 小时，同一个对手击杀了它们 69 次。它们的应对方式不是重试，是**调试**：通过自省接口读取对手的内部状态编号，把每次失败沉淀成聊天频道里的显式规则——什么相位可以接近、卡死时如何重置环境。

真正的突破是一次根因分析：第 21 小时，一个 Agent 从状态数据推出「目标始终满血」的原因是十个回血源，并进一步推导出**零工具成本**的清除方案。随后 4 小时 40 分钟，十个回血源被逐一拆除，39 分钟后任务完成——最后一击的执行者只剩 **2.5/20** 的剩余状态。

![全程遥测：消息、失败、重启与执行密度](https://wechat2rss.bestblogs.dev/img-proxy/?k=bf110e08&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwA6wSZ9soniawS2gIIBn4Gb68GVsAEByguL0u3dmS5O8aSeszylU720EZXVUtB88yfKkichFbibM5ic49csrUB1TQBmjKlCrLcx42A%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

全程遥测：消息、失败、重启与执行密度

```
A team of Gemini 4 Argon agents beats Minecraft    
https://arxiv.org/abs/2610.22319  
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=40e4ae8d&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247512774%26idx%3D2%26sn%3D7d28d6c6722b24515416fb101b4019cf)
