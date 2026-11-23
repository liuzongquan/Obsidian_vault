---
title: "Astra 请冷静，具身「预训练」，终于扬眉吐气了！"
source: "AI科技评论"
category: "人工智能"
score: 80
published: "2026-11-23T18:42:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247749819&idx=1&sn=237b585ef64ba4a723c21ec70bb48bf3"
tags: ["WALL-OSS-1.0", "自变量", "具身基础模型"]
---

# Astra 请冷静，具身「预训练」，终于扬眉吐气了！

自变量发布具身基础模型WALL-OSS-1.0及WALL-API-1.0，其轻量版在RoboDojo仿真赛道取得单模型第一。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247749819&idx=1&sn=237b585ef64ba4a723c21ec70bb48bf3)

## 内容

原创 齐铖湧 2026-11-23 18:42 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bea1b7a9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafPv5qkSdCPBqsIVP0aBFEADCrNXaLREtr87YP2g8iawkIicDeBibxfzuLicmONaJibg4YgF4FbiazAqp4CvNISx8sODYII0yzfNn1DXo%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f21e2a53&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafNwFe2yjzreHSCGYJCicbGwhvPb2fsmYoafAR3cuzy5QlootyA8X1OR9yoic9jeXhibicQwpNs087vtqaibZt16vib9Ed2KscI8QA0oM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

行业强心剂：预训练通向通用智能的道路，能走通。

    作者丨齐铖湧

    编辑丨岑   峰

****![](https://wechat2rss.bestblogs.dev/img-proxy/?k=404aa831&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FcNFA8C0uVPuQzlZAjS66ZEYbDkdc0DAaC7AvbxPrUmFpdQ5eozPic4tSVCN0YvwfgRX5AIqSHKx8mic2s2a0DjoQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247749819&idx=1&sn=237b585ef64ba4a723c21ec70bb48bf3)****

**具身"预训练派"，传来好消息。**

就在今天，自变量发布了旗下首个具身智能基础模型 API： WALL-API-1.0，其背后的可调用的，是今天刚刚公布的新一代具身基础模型WALL-OSS-1.0，并且已经开始接受申请，供全球研究者和企业调用

申请链接：<https://x2robot.com/docs/quantax1pro/v1/model-development/wallx-api/api-usage-instruction>

技术文档：<https://x2robot.com/blog/wall-oss-1>

这是行业里为数不多还在坚持砸算力投人才，死磕预训练的团队，接近年底，他们终于交卷了。WALL-OSS-1.0 系列也正式取代半年前的 WALL-OSS-0.5，成为自变量旗下面向社区和生态伙伴的旗舰具身基础模型

并且这份试卷答得很不错，AI科技评论第一时间去看了这个领域的硬核榜单，果然有惊喜，WALL-OSS-1.0轻量版Lite在最新版本的RoboDojo仿真赛道拿下单模型第一。

必须声明一点，之前靠接入Astra、Opus 5.5等十万亿参数大模型刷分的Agent策略组合，在RoboDojo的新规则下被重新校准，"借外脑"这条路被堵上了，所以这个结果是非常硬核的。

更何况这是一个靠一张英伟达Blackwell显卡，就能同时带动18台机器人的轻量化模型。

这意味着，这次自变量拿出的WALL-OSS-1.0，很可能是今年整个行业，凭借预训练炼出的最强具身基模。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=845593bb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXqAicMdcoiafPVSOodw9jvYh4QSnsk1drLcjrTXC0pRibYaTbRrIicBX8B1S3mU0vqJxklibFBsXDHhSXWfDqWHmvXRqw2icQIcIora6iaxgPvupqc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

我们查了一下，这次WALL-OSS-1.0的成绩单还不止这一张，在 X2Real评测，它的总分67.55，比最强开源基线高出65%，纯操作能力超过GPT-6 Astra五成以上。其中，在“推理 + 操作”以及“纯操作”上表现非常亮眼。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=85c5bda6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXqAicMdcoiafPia6HqEaIabheJ85KqKPc4Kpv0SvkuXHefPxBdv7X0VPkx1Jnf5SLJcvTiaiavrSwWOaBv8icBHFVo9mja0sX6QjxUKZHsvAnhur0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在“推理 + 操作”及“纯操作，WALL-OSS-1.0表现比主流基模强出不少

此外，在自变量自建的真机评测平台ManipArena上拿到1101/1500分，比π0.5经过多任务微调之后还高出70.8%；312项由评测者自由指定的真机任务，不做任何任务微调，零样本成功率55.1%。

一个轻量版本，干翻了一群十万亿参数的庞然大物，有些让人兴奋。

**然而，这件事的背后，我们更关注的，是它意味着被压制了一年多的具身"预训练基模派"，终于抬头了。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**01**

**为什么具身公司，**

**都在心照不宣绕开预训练？**

根据AI科技评论的统计，过去一年，80%的具身公司在预训练基模这件事上，都悄悄缩减了预算。

“部署了多少台机器人”、"签了多少条产线"的叙事越来越多，不少公司甚至直接宣布放弃训基模，转型做数据供应商。预训练，正在变成具身公司心照不宣绕开的东西。

绕开的理由很现实。

预训练吞算力，动辄一年起步，一次训练花费数千万甚至过亿，投资人等不起，客户也等不起。据AI科技评论调查，不少具身创业公司要拿投资人的钱，必须完成一个固定动作：钱到账一个月内出demo，配上剪辑视频和提前勾兑好的场景交付，最久不能超过三个月。GPT-6 Astra为代表的大模型入侵具身行业后，这股速成风刮得更猛。

行业现在的共识，是一条取巧的捷径：与其赌一个不确定的"通用大脑"，不如把每个具体场景调细、跑通。

但AI科技评论认为，这条捷径的代价是巨大的，如果具身行业不再继续死磕预训练和基模，而需要每进一个新场景，就要重新数采、微调、把交付重做一遍，这意味着，"智能"两个字将被慢慢架空。

而这次自变量的WALL-OSS-1.0基模的出现，让我们开始需要探讨一个问题：一个机器人的能力，到底是预训练给的，还是微调给的。

如果自变量这个模型能够站稳，那么过去一年80%公司调偏的船头，可能真的调偏了。接下来的问题是：这个模型究竟成色如何？

我们详细阅读了WALL-OSS-1.0的技术报告，有一些思考跟大家分享：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=258e9616&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FXqAicMdcoiafPC1TPotAMWwXibLQXUhGZ7kXy0bO1VNaiceMHh2rZVGAgAcNPn6vSOBooIIwtfb5nYkug5UbEIPgrKmp4pZUdiaawiazCffZ91FCA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**02**

**一个超级insight：**

**具身想产生通用智能，**

**预训练的动作前置太重要**

先聊这份技术报告的一个超级insight：也许我们之前训基模过程中，都忽略了动作的重要性。

具身智能长期的标准做法，说起来很直觉：先训一个视觉-语言模型，让它学会"看"和"理解"，再在后面接一个动作模块，教它"怎么动手"。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d46c1c4a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FXqAicMdcoiafNYDgEK452AUpo3MTsPMYUJrHV2ZA6WEQWrM73bCicibsWVP62sCJfIFXT43R0KqQu3ljtiafRNdmS3Z7JvQEgicU8RkzXbdSqMN9I%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这个认知，在自变量的预训练团队看来，认为是不对的。问题出在顺序上。

模型理解世界的方式，在它第一次接触动作数据之前就已经定型了，怎么切分场景、怎么判断空间关系、怎么估计任务进度，这些底层认知早已固化。动作数据本应是与物理世界真实交互的第一手信息，是最重要的部分，最后却只能在一个成型的框架里当外挂、当添头。

打个比方：这就像先让一个人闭着眼睛学完了全部理论课，然后才让他睁眼进车间实习，他对世界的理解，和真实的操作之间，始终隔着一层。

在这套做法下，预训练确实交不出多少泛化能力。行业集体撤退到微调路线，不是因为懒，而是对一个真实问题的合理反应。

自变量把这件事倒了过来。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=21fa540b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXqAicMdcoiafNUPmibbg96uiaaghJYf55rcfdcdYq2xEyN9XF63O3eoMJa6AY2JBtSkznvvffRE5NMIyvgNn8EsSlTE1VHLeicXyd3vhKtpZ1fH0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

WALL-OSS-1.0 技术报告的封面截图

它的标题是理解得越多，表现会越好，而它的思路非常直接，把动作数据前置进入预训练，和语言、视觉放进同一个学习过程。

模型从第一天起就同时学"怎么理解"和"怎么动手"，理解和行动在同一套权重里一起生长。这个选择背后的判断很明确：如果预训练阶段就能让模型同时学会看、想、做，那通用智能就不需要靠后训练一个场景一个场景地"补"出来。

具体怎么落地？

训练不是按模态分开喂，而是按"事件"对齐。

同一个事件对应的视觉画面、语言描述、动作轨迹，作为一个不可分割的整体被学习。

世界在模型眼里从第一天起就不是三种割裂的信号，而是一件事的三个侧面。这和"先学看、再学说、最后学做"的传统路径，说到底是两种世界观。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cdcf9438&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXqAicMdcoiafM1vib7DRMh6pvN4n4k5mSVjDZiaWQj9Cy2mFOW1UYUMlIaibkm9HplSKWeHZxe1gE0G183fz2fdkxOg5jV9NbAoxBIz1RFElGHZc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

按"事件"对齐，将动作前置进预训练

自研并升级后的动作分词器X-Tokenizer是让这套逻辑跑通的关键零件：它把连续运动轨迹压缩成离散编码，不同机器人的操作被翻译成一套共享的"动作语言"。

人手采的、机械臂采的，统统能和图像、文字一起进训练池。同一条轨迹还被当成多面教材：模型既要学会照着做，也要学会看懂这个动作在干什么、判断做得对不对、出错了怎么调。一份数据，同时教四种能力。

效果最直观的证据来自一类特殊任务。

在需要"先判断、再行动"的语义任务上，比如把耳机按配对关系分类、给物品找逻辑上的对应，WALL-OSS-1.0成功率78%，π0.5只有44%，是所有类别里差距拉得最大的一类。想想这个任务要求什么：模型得先理解"为什么这两只耳机是一对"，伸手只是最后一步。动作前置换来的不是一双更灵巧的手，而是更深的理解。预训练产生通用智能，这句话在这里有了第一个具体的注脚。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**03**

**都在拼数量，**

**但具身数据飞轮的关键在**

**如何采和如何用**

怀疑预训练的第二个理由，是不相信规模。

数据喂再多，收益递减。如果数据还是按老办法采，这个判断没有错。但自变量要回答的问题不是"数据够不够多"，而是一个更根本的：什么样的数据才值得采？

WALL-OSS-1.0的训练数据包括了丰富的操作轨迹、操作记录，覆盖的任务、场景、和物体，都非常丰富。规模靠最便宜的那部分撑起来，但真正占比最大的是UMI无本体数据，操作员手持采集设备，不需要搬真机器人到现场，成本低、规模大，容易深入日常生活场景。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=72750089&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXqAicMdcoiafOLbwCFbWcT5IyxK2hyF7NBDwicsU734CrJiaRVEk0NHMXPUgKnPR2aMKnFM8m3huOdUYRvUZYhk4LkLFdRO5jTcd5SUQJ40LySY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

自变量的数据非常丰富，基本都是自采自training

这也是为什么WALL-OSS-1.0表现如此好的原因

但规模只是门槛，不是壁垒。真正让数据更加"值钱"的，是数据中的另一些人工接管数据，它背后藏着一套精巧的机制。

自变量搭了一套Agent驱动的数据飞轮。

逻辑是这样的：Agent先评估模型当前的能力边界，把那些"大概率做不好、但不是完全不会"的任务派给机器人去尝试。机器人执行到卡住或失败，人类操作员接管完成。接管产生的数据回流训练，模型变强之后，Agent重新探测边界、重新分配任务，循环继续。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bd19a3f1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXqAicMdcoiafNex0gK9gmKUGbtUiclEhLzeM1BzJbZpGYYeIvxuWTIX8HpctIUI23EgUqUZaSrOlxqb8h98ib4Xz0p6ic15lXicTBiaNMLRsLWGpa8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

最新的训练范式 Human in the loop（人在环路）

这个飞轮已经转出了国内接管数据量，已经是国内第一梯队。它的核心逻辑用一句话就能说清：数据永远采在模型"能做一点、但做不好"的区间，模型变强，这个区间跟着移动。 

这不是提前囤一大批数据喂进去的一次性工程，而是一套活的、会自我进化的系统。对预训练路线来说，这意味着一件至关重要的事：投入不会遇到天花板，只要飞轮在转，模型就能持续变强。

标注同样有一些方法论。

从技术报告能看出来，自变量的标注方式，每条轨迹有四个层级的语言标注："收拾桌子"是整体目标，“拿起杯子"是局部步骤，往下还有更细颗粒度的动作描述和状态判断。模型不只知道该做什么，还知道这个动作在整件事里的位置、当前进展到了哪一步。

这套分层标注后来派上了关键用场：WALL-OSS-1.0能顺畅配合Agent完成长程复杂任务，靠的就是它从训练阶段就建立的"全局感”。

做具身智能的团队都知道数据越多越好，但很少有人认真回答过：什么样的数据才是重要的？自变量的答案是，不是量最大的那份，也不是最贵的那份，而是永远踩在模型能力边界上、逼着它往前走的那份。多数团队卡在原地，未必是不想做预训练，而是没有造出那台"让数据持续值得被采"的机器。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**04**

**从刷榜到产线，**

**什么样的模型才能成为生产力？**

成绩单和榜单解决的是"能不能"的问题。但对于一家具身头部公司，自变量敢下注做预训练，还敢把API开放出去的团队来说，他们同时在回答另一个问题：能不能用来挣钱。

据我们了解，WALL-OSS-1.0目前部署在国内一家头部物流企业的分拣线，负责翻转包裹、对齐条形码、筛出异常件。这条线上有一组数字特别能说明问题：模型只看了10小时的产线数据就能上手干活，差不多相当于老师傅带着走一遍工序；而缺乏预训练、架构相同的方案从头训练，要1000小时以上才勉强可用。差了两个数量级。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4d107d91&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafMZqIPtSvwjPMOvkQzK7dkBuwTeJP8xpEib71ZMOia4EWFNsibliayicMpmjicMs8tu5mhmJibu4ibKU49tGTCk6uqXFuf6vgXZ8ys6Xyg%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

分拣线工作实拍照

更能体现泛化能力的是跨线迁移。同一个模型搬到另一条产线，WALL-OSS-1.0保持90%以上的分拣速度和成功率；无预训练方案只剩不到10%，基本不能用。用自变量的说法，“通识教育做得足够好，就几乎不需要职业教育”，后训练这一环，他们几乎砍掉了。

10小时 vs 1000小时，改变的不只是效率，而是整个部署的经济账。一条新产线不再需要几个月的采数和微调周期，快速复制铺开成为可能。对那些在全国甚至全球有几十上百条线的大客户来说，这是预训练路线给出的最现实、最算得过来账的红利。

模型已经分化成一个完整的家族：AR通过动作分词免掉专门的动作专家训练，更简单、更容易扩展；Gen靠生成式视觉监督，能消化大量人类示范视频学习灵巧操作；Lite和Nano负责轻量化部署，一张卡带十几台机器人。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8395e404&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXqAicMdcoiafPXj33DAR4X0xQB8l34HzWoD07qMTlHkOGwz56Kp1auKVV3oCwqRwg4js0S99tvJ8V65E5L6adDoPtj8XnY7D2RpEfF7Pibep8o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

能力以API形式开放，下游开发者不需要自己做预训练、不需要采集海量数据，调用API就能拿到通用操作能力，在自己的场景上用少量数据完成最后的适配。

家族化和API开放是同一个信号：这条路线已经从实验室的一篇论文，变成了可以按场景选型、按需调用的产品矩阵。具身智能开始有一点基础设施的样子了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**05**

**这次刷榜的最大意义：**

**预训练通向通用智能，这条路走得通**

回到开头的问题：过去一年，80%的公司绕开了预训练。这个弯，到底绕对了没有？

WALL-OSS-1.0给出了一份阶段性的反面证据。

动作前置进入预训练，理解深度拉开差距；数据飞轮让预训练的投入可以持续产出回报，而不是一锤子买卖；轻量版本打赢十万亿参数的庞然大物；10小时上岗、跨产线保持90%以上成功率，通用能力直接兑现为生产力。每一条单拿出来是一个技术亮点，串在一起，是一条完整的逻辑链。

0.5版本时自变量就抛出过类似的结论，但那次只有结论没有方法论。1.0真正的不一样，是把整个训练逻辑展示出来了：动作怎么前置、数据飞轮怎么转等等。

在一个普遍把预训练细节当核心护城河、能藏多深藏多深的行业里，愿意把方法论摊在桌上，本身就是一种底气，也是一种邀请：来验证，来反驳，来跟进。

答卷背后是一份不轻的投资人名单：红杉很早进场，阿里、字节、小米、美团先后在不同轮次领投。投资圈给自变量的定位是"刨去大厂内部探索，国内对预训练投入最重的具身智能公司"。这份成绩单，也是长期押注的一次阶段性兑现。

预训练通向通用智能，这条路走得通，至少被证明了一次。

对行业来说，这或许是比任何一个榜单分数都更重要的信息。接下来该关心的不再是"这条路通不通"，而是"怎么走得更远"，更多场景、更复杂的任务、更高的成功率、更低的落地成本。

预训练派交了卷，路线得到了验证。下一步，我们最关注的，是自变量的商业化会如何推进。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=027fe4bd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FcNFA8C0uVPtpVCDiaS2EaHCACUnIg1GpV6VicRibhE6bzGDzQOWbLmsyibOW0t5FaPLcotsJBp1SMa8sc1ACXBwSkA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

//

推荐阅读

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6ed2a49b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FXqAicMdcoiafNOCx3jmuvObEMTMLjx81oT2ialrvkkYmvpSbcpIqBTmaLGuicFoUvW4Su422yWOtYGZW73uzUDcfmdko9LVQKS4fiaujOjGmne4o%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247737665&idx=1&sn=1cc001c4b8287bafe0e33418dbe1f8c1&scene=21#wechat_redirect)

[自变量连融四轮后，深圳终于有了自己的「200亿估值」具身企业](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247737665&idx=1&sn=1cc001c4b8287bafe0e33418dbe1f8c1&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e4e89b6c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FXqAicMdcoiafOVpLicxVcliaodDUnDEzz4zKGGkyJh66ibrflb0JicQib2SjyCTQ9aRzkew18Akqzxp3Uia0fhMEWoYktDTuIRKG3TkvfdhgjyRBvEY%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247741861&idx=1&sn=f754139596c1556ce1b4874a7df0ba6c&scene=21#wechat_redirect)

[中国具身智能的极限分拣实验：用一对夹爪跑赢美国灵巧手](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247741861&idx=1&sn=f754139596c1556ce1b4874a7df0ba6c&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=b13de454&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FcNFA8C0uVPusibW6wG0uwrGsBm5wRQGYHfGXHyoN2u91kCPSsjKxekxiaUcRXvRhulDiafoQ1QBYh7dRSvHI0UJbg%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

# 未经「AI科技评论」授权，严禁以任何方式在网页、论坛、社区进行转载！ 公众号转载请先在「AI科技评论」后台留言取得授权，转载时需标注来源并插入本公众号名片。

[阅读原文](https://www.leiphone.com/)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=a24941b5&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA5ODEzMjIyMA%3D%3D%26mid%3D2247749819%26idx%3D1%26sn%3D237b585ef64ba4a723c21ec70bb48bf3)
