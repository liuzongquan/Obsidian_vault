---
title: "掀翻GPT-6 Astra智能体，国产具身大模型杀出一匹黑马"
source: "PaperAgent"
category: "人工智能"
score: 82
published: "2026-11-24T09:02:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513928&idx=1&sn=c1579f574837d8aba23c9592a111a2a3"
tags: ["WALL-OSS-1.0", "自变量", "具身基础模型"]
---

# 掀翻GPT-6 Astra智能体，国产具身大模型杀出一匹黑马

自变量发布预训练通用具身基础模型WALL-OSS-1.0，RoboDojo仿真单模型榜第一，支持零样本操作并开放API。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513928&idx=1&sn=c1579f574837d8aba23c9592a111a2a3)

## 内容

PaperAgent 2026-11-24 09:02 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2c60723b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCqTZh25kmD8UhvcR0vn3XiavQ8H0tzhVWI2u3l5xOdDo9cPODiafQOvmMmgTRdHg6vib6L4icvsNibhSeXlC2lxe30pN4icuL1p6FQM%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

昨天刷到一张榜单截图，给我看精神了。

**GPT-6 Astra、Opus 5.5**等十万亿参数模型的**Agent**策略，竟然被一款单模型反超了。

![在主流榜单RoboDojo仿真赛道，单模型排行榜，WALL-OSS-1.0拿下第一名](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5869954&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAJia8jZw7KqVFrfKCibCJOQxNhkic2zsjOgsl1yBTXpfUOV1gmeajmXA7p2IiaCTfCOibvQdVYLuPF8icOO6MniaFV1qNolue0GibMsq4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

在主流榜单RoboDojo仿真赛道，单模型排行榜，WALL-OSS-1.0拿下第一名

这款模型叫**WALL-OSS-1.0**，**国产的**，来自**自变量**。而且竟然发布即支持 API 调用，也就是 WALL-API-1.0

它是一款预训练的通用具身基础模型，仅靠**预训练就具备很强的通用智能**——面对新任务不做任务微调、不需要新任务示范，直接零样本上手。

![WALL-OSS-1.0零样本能力演示](https://wechat2rss.bestblogs.dev/img-proxy/?k=6d1acc44&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwACJzIlRUWRnkzkxK0PiaRxMNDCTibuUGQiaXbkR1xvIJdzUHaicrX6pGN2DSpVz5Y30xrIAhCsVRC8T35YIaQMnROd7FZBGO8u67o%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

WALL-OSS-1.0零样本能力演示

这事值得好好聊聊。

## 01 具身AI竟藏了个Bug

具身智能过去两年的一类常见玩法，是先训一个视觉语言模型，让它看懂图片、看懂文字。等理解能力定型了，再加一个动作头，让它学会怎么用手操作。

听起来合理对吧，先学会看，再学会动。

但这里有个bug。

![学用筷子：动作与物体理解同时成长](https://wechat2rss.bestblogs.dev/img-proxy/?k=7a90e38c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBg0dtbQ9d0aHnxN166523eaUh5VW1bXOLDFQYkknT9C6o6iaJOAJaGGqibdoljIwE3uTibmor6Y7wcxXicrCUENZofdx30icgokJQ8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

学用筷子：动作与物体理解同时成长

你想想自己怎么学用筷子的。你小时候学夹菜，你妈在旁边说「轻点」「别掉」，你一次一次试，每一次手指的力道都在调。这个过程中，你对「夹」这个动作的理解，跟你对「筷子」这个物体的理解，是同时在长的。

传统具身训练不是这样。它是先让你看一百张筷子的照片，等你把筷子的长相背得滚瓜烂熟之后，再给你一双筷子说，来，夹。

理解世界的方式，在接触动作之前就已经定型了。

自变量这次没按常理出牌，直接让动作在预训练一开始就进场。

## 02 WALL-OSS-1.0预训练智能破局

自变量让**动作数据前置**，跟语言、视觉数据一起塞进预训练里，让「看懂世界」和「动手干活」在同一套权重里长出来。

为此它改了自己的动作分词器X-Tokenizer，把连续轨迹压成有语义的离散编码，把不同机器人的操作数据翻译成一种共享的「动作语言」。像给动作发明了一套字母表，然后这套字母表就能跟图像、文字一起，进入同一套学习框架。

![原生VLA统一预训练架构。](https://wechat2rss.bestblogs.dev/img-proxy/?k=d94bd992&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwByML6w88Hu7gbNwkfCQbsEkicCtFzEbWufn4P95RHArdau3Gdx1twkaZh2gkOrNDiaEIubLQQUC1YDnGclUaJDwJOy8aDI8vTY8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

原生VLA统一预训练架构。

有了这套框架，模型就能通过扩大数据规模继续长。

值得关注的是，这次数据大头是操作员手持UMI采集的无本体数据，不需要机器人本体，人拿着设备在真实环境里做动作就行，成本低、规模大，是真正能把数据量滚起来的那一类。

![训练数据覆盖全景。](https://wechat2rss.bestblogs.dev/img-proxy/?k=a76a940b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwD0MsJ5ZKO9lCJrO9g0lA8fo0MROZzEj4OVGb2xGv0icSW8oxT5lLqIqL7NbTDLaOic1vCiaDhqh57saibkLJ1NtQJ8pYDCJicOHytI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

训练数据覆盖全景。

还有一块数据我觉得特别关键，**人工接管数据**。

它追求准。自变量建了一套接管飞轮，让Agent去评估模型现在能干什么、干不了什么，把任务分给机器人，机器人卡住或者干砸了，人类操作员接手。这些「卡住」的时刻，恰恰是模型能力边界的精确坐标。

![Agent驱动的接管数据飞轮](https://wechat2rss.bestblogs.dev/img-proxy/?k=aa40a750&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCWv9KO7fcZcXmsYafAJ6DiagsdvwUXG3lWCTDA2Wz9wjWkx7fskLbwz15Viar1BcibmQToEen0dR9H1Cy8GhuGicWXdo9A8bsrwR0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Agent驱动的接管数据飞轮

这就像你教徒弟，不是把所有活都教一遍，是专门盯着他干不好的那部分反复练。练的不是他已经会的，是他即将会的。

**WALL-OSS-1.0训练的时候**，给轨迹做了四个层级的语言标注。比如，「收拾桌子」是整体目标，「拿起杯子」是局部步骤。

四层，从粗到细，一层一层挂上去。

这么一来，「收拾桌子」这样的整体目标，它听得懂；「拿起杯子」这样的子任务，它也能接。

![四层语言标注体系：同一条轨迹按任务（L3）、子任务（L2）、动作（L1）、片段（L0）四个层级做时间对齐标注](https://wechat2rss.bestblogs.dev/img-proxy/?k=61bb0c5e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCP06wJ8rFSHZ8x1DNfxBauTNE7kJrAzVWkp5anjU7rFhPGEJz9SBWH9TBCNAVibaOiaiaOXJ3veLYaY2F42zdNxeOHExYLZeJDZ8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

四层语言标注体系：同一条轨迹按任务（L3）、子任务（L2）、动作（L1）、片段（L0）四个层级做时间对齐标注

再配上自变量自己的 **XR Harness**，场景推理、任务规划、目标拆解，Harness 把高层任务拆成一条条具体动作指令，再由 WALL-OSS-1.0 根据视觉观察逐步执行，一条链走下来。你只要用语言描述想干什么，剩下的，交给这套组合去组织。

XR Harness已开源，想自己跑跑的，传送门在这：**<https://github.com/X-Square-Robot/xr-harness>**

![XR Harness三系统协作框架](https://wechat2rss.bestblogs.dev/img-proxy/?k=cccd9c37&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAMXIFtNg7uCj8icbDH5odxTyvSbTmVDofxxWAM129zzZ4vse4M4Mmep3088Bourl2icNVichfXWnnazNEDkAxFDAOAVvNW8FpB1c%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

XR Harness三系统协作框架

这块解决的不是「机器人能不能干活」，是「机器人能不能听懂人话去干活」。前者是能力，后者是可用性。一个能力再强但只能执行固定指令的机器人，在真实场景里就是个昂贵的复读机。

## 03 评测效果：零样本打赢微调

训练完了，拉出来遛遛。

312项任务的开放式评测，零样本，不微调，不针对任何特定任务做适配。成功率55.1%。

这个数看着不算高对不对。但你得看它面对的是什么，复杂桌面、从没见过的工具、光照变化、任务做到一半被打断、甚至换个机器人接着做。在这些条件下能完成超过一半的任务，而且一次微调都没做过。

![312项开放式零样本真机评测](https://wechat2rss.bestblogs.dev/img-proxy/?k=d1750cb6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAiaicOS7zX1AvSiaicT5A0teFakQ0T26hS8VWASWIbXHfsH9SCa2iaWApaGSE4Dus4JoWxRc93IwffU0B4qicjyy1iatCEiap5iaBenHQQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

312项开放式零样本真机评测

然后是ManipArena真机评测。WALL-OSS-1.0只靠预训练，拿了**1101/1500**。对比一下，WALL-OSS-1.0 零样本分数比经过多任务微调的π0.5还高70.8%。

![ManipArena真机评测结果，WALL-OSS-1.0总分1101/1500、整体成功率50.67%、语义任务成功率78%](https://wechat2rss.bestblogs.dev/img-proxy/?k=8e9168de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBnibxDQKJ1L4BF8Y7iatoZm4iayanHziaYyKP1prgO7bzoXaxHlicvm7fhJQt8DCLrw76kyjHRTwb9w5vFRS5MRtFb3tGTGoapLC2E%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

ManipArena真机评测结果，WALL-OSS-1.0总分1101/1500、整体成功率50.67%、语义任务成功率78%

表现最狠的是那种「先判断、再行动」的语义任务。比如给你一堆耳机让你分类，比如把物品配对。这种任务难在哪，难在你不光要会拿会放，你得先看懂这堆东西之间的关系，再决定拿哪个放哪。WALL-OSS-1.0在这个类别上成功率78%，π0.5是44%。

差出来的这34个点，归功于理解与行动在预训练中共同建立，所以面对新物体时能先判断再行动。

## 04 投产落地：仅10小时上手

自变量把WALL-OSS-1.0部署到了国内一家头部物流企业的分拣产线上，干三件事，翻转包裹、对齐条形码、筛选异常件。

关键数字在这儿。基于预训练智能，模型只需要10小时数据学习产线工序，就能上手。而缺乏预训练的对比方案，需要超过1000小时。

10小时，和1000小时。

更狠的是迁移。这套方案从一条产线搬到另一条产线，仍然保持90%以上的分拣速度和成功率。无预训练的对比方案，迁移之后只剩不到10%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=94a7cdfb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCs1DiaPE8U5WNTGFHEroT36SiayxwDIgj8ClrFnqUfTiaEEaUceWo3vkk8pLaibDMLzyVs5htLNO5SJVSgJ3jDibicOyN95yxgUzSRA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

国内头部物流企业的分拣产线

这个对比我盯着看了很久。90%和10%，差的不是一点优化，差的是一个能不能用的分水岭。产线这东西，你换个场景就掉到10%，那等于每条新产线都得从头再来一遍。10小时能上手的东西，和1000小时才能上手的东西，在商业上是两个物种。

我把这个叫做「通识教育」的价值。一个受过通识教育的人，你把他扔到一个新岗位，他看两眼就能上手，因为他底层的理解框架是通的。一个只受过单一岗位培训的人，换个岗位就得重新培训。

预训练孕育的通用智能，就是给机器人上了个通识教育的底子。

WALL-OSS-1.0上了榜，进了产线，自变量顺手把API也完全甩出来了，想自己上手折腾的，直接戳：**<https://x2robot.com/docs/quantax1pro/v1/model-development/wallx-api/api-usage-instruction>**

## 一些感受

自变量团队自己说了一句话，我挺喜欢的。

「理解世界的智能与世界交互的能力，构成了更强大的模型，是我们迈向通用智能的里程碑。」

注意这里，不是先学会动再去理解，是理解和交互一起长出来的。

![WALL-OSS系列演进路线](https://wechat2rss.bestblogs.dev/img-proxy/?k=040a3c25&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwB6zLFrk0CPbaEqhOxaFM0fkIm3BIPnkgp9J8LB91ql6n4SeLNOL4Z7BCqddGxicWxDRFwAmC8M1n8PH6XkrZAoaPAiaPke9VxYA%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

WALL-OSS系列演进路线

这次，国产具身模型，上了榜，进了产线，开了API，10小时就能在一个新工序上干活。

WALL-OSS-1.0展示了：预训练这条路，在具身模型上也能长出可迁移的通用智能。

这只是开始，虽然天还没亮，但东边已经泛白了。

剩下的，就看这个飞轮转多快了。

```
技术博客（英文）：https://x2robot.com/en/blog/wall-oss-1  
技术博客（中文）：https://x2robot.com/blog/wall-oss-1
```

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=8308d049&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247513928%26idx%3D1%26sn%3Dc1579f574837d8aba23c9592a111a2a3)
