---
title: "一篇关于Agent Memory进化的最新综述"
source: "PaperAgent"
category: "综合"
score: 80
published: "2026-11-18T11:56:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513775&idx=1&sn=d9a372ec69ad13853433d3379454d2a3"
tags: ["Agent Memory", "综述", "多模态记忆"]
---

# 一篇关于Agent Memory进化的最新综述

80位学者综述多模态Agent记忆，梳理299个架构与82项基准及三类记忆表示机制。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513775&idx=1&sn=d9a372ec69ad13853433d3379454d2a3)

## 内容

PaperAgent 2026-11-18 11:56 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b87d26d4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDBCsqicwmJVLmSqlJ2VGibViaibFpsMwkYBhcE8PomWEHF0aOycU8QAbAlJkUQ14U3cKhZGSW1micGXjVZF0aC5jfQibJOfstPL7peU%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

**Agent**看到杯子被移动后，怎样记住新位置，并在之后的任务中使用这段经验？当信息来自**图像、视频、语音**和交互过程时，记忆既要保留细节，也要随环境变化及时更新，Agent Memory该如何进化？

![作者：Minghao Guo、Qingyue Jiao、Xiujin Liu、Jianhong Pang、Ruimeng Yang 等；机构：罗格斯大学、圣母大学、密歇根大学、复旦等](https://wechat2rss.bestblogs.dev/img-proxy/?k=1030e9e6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBYMkzSibb4746UPwgQN4mPHzc7Rj4HUD7hG2NbqfMP7e1sYNTLf3Xc1EDiaic3Mh696LARLxc7MT5zicaHRDEpSB8YSXm4YATMrOU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

作者：Minghao Guo、Qingyue Jiao、Xiujin Liu、Jianhong Pang、Ruimeng Yang 等；机构：罗格斯大学、圣母大学、密歇根大学、复旦等

来自37家高校及研究机构的80位学者共同完成这篇综述，覆盖**图像、视频、音频与语音、GUI、具身与3D环境**，提出形成与表示和记忆管理两条分析轴线。

*多模态记忆生命周期*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=642d2f3f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCfQBicnOm8vf17OKJ56nm4Fe8A3xZNRkiaBvypuibicOicM8Gqh1LRjQHgDLO1nvgfgqsaPqASVc9R867Py12eibVfZtL4NeExnyPibI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg) ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=70b091a3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBILONsmb5F6yib1hEBMpwovV01RdiazWaomsenVmiaibFzibp8utn14z1XXLYJVtp4MRGMRyY0PNOaq33lAy2CoKpesGdkAEP90wXc%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

综述收录**299个架构和82项基准**。项目主页和仓库持续接收相关论文投稿，并整理更新。项目以知识图谱的形式清晰的勾勒出了最新**Agent记忆系统**的关联关系。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=eccb3b56&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDSHN8iaQILIE0Fm0Eeqy4OC48Nn0a9p4Q7V8GyNEjYuJibbEV2IxyjgRyu6PYrkXJh2CG62UfvhJQSf3wP7Bbv0AugibGPVykhbs%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

全部转写成文本可能丢失颜色、布局、声音和空间细节，完整保留原始数据又会增加成本，归纳三类表示机制：

* 保留原始证据或模态特定表示；
* 转换为文本或结构化记录；
* 内化为潜在状态或模型参数。混合架构组合多种表示，并可通过来源链接回溯证据。

![图1 多模态智能体记忆的发展时间线](https://wechat2rss.bestblogs.dev/img-proxy/?k=b9b3df07&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwA4LH60ibGBwYJ0pqNEycjqpVa4lsGeeQJgckodmOuk6KeNcfrFGc2aX6UXWkyupT34EdibHnJTd0lWoviaBYO2V7DWVAOAR17YMI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图1 多模态智能体记忆的发展时间线

按记忆单元、表示方式、更新时间和管理策略标注研究，使视觉对象、视听事件、界面状态与空间地图能够在同一框架下比较。

![图2 双轴分类框架](https://wechat2rss.bestblogs.dev/img-proxy/?k=88d0707d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDnYX4ib44RXIySNtZQ9l0dKjVsv0kewicU3eOicSIzDo5TKwDhHWWI1obTKiclYftZiclSw4jlNglLc3yb373L8G7RkkapkDHopocY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图2 双轴分类框架

* **T1 静态记忆**：形成后保持不变。查询可以返回不同结果，但不持续改写记忆条目、索引或元数据。
* **T2 动态记忆**：允许写入观察、合并记录、修正事实和调整优先级，但管理这些操作的策略保持稳定。
* **T3 自进化记忆**：利用任务结果、验证器判断或用户纠正，持续调整未来的写入、维护或检索策略。修正一条记录属于状态更新；改进处理后续记录的规则，才涉及策略进化。

![图3 管理层级](https://wechat2rss.bestblogs.dev/img-proxy/?k=505d6eba&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBhTjyibAibEkXjU77vHd9KH5Z4GwxvwlwhA8QPHsDUP7LPGCbmOJXqJZkyeTwDgPRAsQSe8HBGGPxnXiaMBFQI32sJWeqvzL9Tsg%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图3 管理层级

46.8%的架构采用混合表示。表示方式决定哪些信息可被定位、更新和核验，管理策略决定这些操作何时发生、如何执行。两者需要共同设计。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=56d66093&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F5gibgibpTuuwAU10UOicRXuOb34w9Is5friatjwM8YSenWib45JM8QcGFwC6PcpicYOGFjsGD74EE2CukS75ibSxaCg39M5efupBTlx1mnq1qSOAho%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*图4a 按模态着色的研究分布，动图展示时间变化。*

在297个架构中，T1有76个、T2有204个、T3有17个。T2占68.7%，表明动态更新已成为主要路线，部署期间根据反馈改进管理策略的系统仍较少。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3c8cae62&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F5gibgibpTuuwDpaYYWJLCv5ndJriafGjsmjx8XC26bruATt61a992QFvhuUvl6QmEc5vzONz7ZOEOxaRWJicoWU0aA6EiaibpYDIniaIGk8bibM1Lr4%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*图4b 按T1、T2、T3着色的同一组架构。共包含297个架构。*

任务成功不能单独证明记忆有效，答案也可能来自当前上下文或模型参数，因此**整理82项基准与评测资源**，涵盖长程证据、状态变化、冲突记忆及依赖记忆的行动等问题。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f32948f9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwA0P0IYdtYMtCFehqHLJ4fiaByWXoYrlqOM1ibv1KI4XDPjWdObz7nW4r3ym03lTfSakkMt2HcJvEGg1FsLBa6VLrctMUCoprIMQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg) ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=988e0735&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCbs1YvMr7iaVTzYIIq8mNia1wnqfXdmELDumdXdy67qpWdvwzw3tOCD0Lr67IxrkYV1gZkkOddrrgM3eJUV2zCc6K9wD76LiapvM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg) ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=57da0c4d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDV2Nnmib0RKKEibeY9JyvAg3E3Ighot0BHmWXYGsr1NnCHibicwia7icbZ65ztd7j0ASU9zNkusnnpOicyM7LGOM6aetgFaWOmsKRSso%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

评测应分别检查形成是否忠实、更新是否有效、检索是否准确，以及取回的信息是否影响决策。删除或替换检索结果进行反事实比较，有助于检验智能体对记忆的实际依赖。

![图5 记忆系统的概念性实现框架](https://wechat2rss.bestblogs.dev/img-proxy/?k=d418e7f4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDszGibRUcvzrmHlgJBf3WlmBywYxfmXaiaJUkfcgD7WZFgiatuZjWjtH4aexk0HTcZ1SLia9a5U0PoqR6C7yichJiaSkbsxNRG98960%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图5 记忆系统的概念性实现框架

下一步需要让压缩记录保留证据回溯路径，区分当前、历史和失效状态，并将任务成败追溯到具体的写入、合并、遗忘或检索决定。长期评测还应检验资源受限时的可靠性。

![多模态智能体记忆中的表征。](https://wechat2rss.bestblogs.dev/img-proxy/?k=848596ae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDsvJUtdwn0ujqNUcz2Y1Pj2Hib9gADYwuczZjmfs3ACOGx3uuDibLhjhZa5lrOOU37XWOfFFrIAJ8kN6LSDtYS269JT0zBVNYHc%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

多模态智能体记忆中的表征。

记忆及其管理为自进化智能体和递归自我改进（RSI）提供经验与反馈基础。T3展示了管理策略持续改进的一条路径，但能否带来可迁移的长期收益，仍需验证。

```
Seeing, Maintaining, and Learning: The Evolution of Multimodal Agent Memory  
https://arxiv.org/abs/2610.19366  
https://seeing-maintaining-learning.github.io
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=9cdc523e&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247513775%26idx%3D1%26sn%3Dd9a372ec69ad13853433d3379454d2a3)
