---
title: "无需Agent！Manifold AI流形空间登顶RoboDojo主榜，物理AI开始创造生产力"
source: "AI科技评论"
category: "人工智能"
score: 78
published: "2026-11-29T21:57:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247750349&idx=1&sn=1ceb5ce35423b307e866dd7b5dc545d6"
tags: ["Manifold AI", "WorldScape Policy 2.5", "RoboDojo-Sim"]
---

# 无需Agent！Manifold AI流形空间登顶RoboDojo主榜，物理AI开始创造生产力

Manifold AI的WorldScape Policy 2.5-Preview以36.05分登顶RoboDojo-Sim主榜，并在Bench2Dex纯视觉赛道第一。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247750349&idx=1&sn=1ceb5ce35423b307e866dd7b5dc545d6)

## 内容

AI科技评论 2026-11-29 21:57 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=78de00a0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafPoZbzibXlZftnFVDdyTWiaJyiaDoyvoyyDyyZ6xpRicnLKz3vGOeLmowUf3meyLno46Ihqocn6zs2PeFibKq1qj631cktfsHFh93dk%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1b591b5e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXqAicMdcoiafP4Yd1rD2ZNhCkUgUSPy6cIR4kYKyzskLiazoYoFhMcDrHuGWu1HqbCQdiaxdZUTK31aXqia3aucbbMHHJkZDNIM0k93tSjpRibXicg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

分数之外，世界模型从实验室迈向真实产线。

    编辑丨李 希

****![](https://wechat2rss.bestblogs.dev/img-proxy/?k=404aa831&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FcNFA8C0uVPuQzlZAjS66ZEYbDkdc0DAaC7AvbxPrUmFpdQ5eozPic4tSVCN0YvwfgRX5AIqSHKx8mic2s2a0DjoQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247750349&idx=1&sn=1ceb5ce35423b307e866dd7b5dc545d6)****

Manifold AI（流形空间）登顶RoboDojo-Agent并维持一个月后，团队模型再次取得进展：**在新一轮RoboDojo-Sim主榜评测中，WorldScape Policy 2.5-Preview以****36.05分的宏观成功率分数位****列第一，**显著超越英伟达、OpenAI、Physical Intelligence等多家知名公司。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f3cd7e49&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FXqAicMdcoiafOWg72icCmq6H9zY9jmSsZu6OnsYznYsbU53cB4icBpKawgu1h6OB7zCYwVP0EgWfyLTwduEpaN8XaeXlQqEe0bJCJE8XRjGmHys%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**11月29日*Manifold AI模型在RoboDojo-Sim主榜珠峰登顶图*

同时在双手灵巧操作基准 Bench2Dex 上，WorldScape Policy 2.5-Preview 也拿下了纯视觉模型赛道第一。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=98e63326&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXqAicMdcoiafNKYEtP1Vn072KEDEhAozXEH9ibGgt3jz0Pt5yowjVRTWIS3icASbInM0gLDuDFM3H7Yd4a3iaGZ4kwRAlicUR7eMkOUkeOeeK6P6Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*11月29日 Manifold AI模型在Bench2Dex-Vision Only主榜登顶图*

榜单之外，工业产线提出了另一套考题：机器人能否在环境和物料变化后继续完成多步操作，并在稳定高节拍下持续运行？

榜单和产线不能相互替代，但它们共同构成了一套更完整的检验。这次笔者也从这两个视角，记录WorldScape Policy的进展。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**01**

**在“沙堆”上攀高**

RoboDojo由香港大学多媒体实验室（MMLab）等全球近 20 所顶尖学术机构共同发起，整套评测包括 42 个仿真任务和 18 个真机任务。

RoboDojo-Sim主榜关注策略模型在仿真环境中的实际执行能力：不仅考验模型是否理解任务，更检验其能否将理解转化为连续、稳定且可复现的操作，并在物体状态变化、任务链条延长及环境扰动下保持可靠表现**。**

Bench2Dex 是当前公开对比中构型覆盖规模最大的双手灵巧操作仿真基准，由上海交通大学、复旦大学、香港大学等 7 家产学研机构联合提出。它将 12 种机械臂与灵巧手组合纳入同一套评测，用双手弹琴、精细装配等 26 项长程任务，考验指尖控制的精度和双手配合的时序。以拼图装配为例，在没有指尖触觉反馈的情况下，机器人要从画面中辨认拼块的朝向，协调双手调整位置和角度，把边缘对齐后再将拼块嵌入。

近两月以来，海外闭源大语言模型的发展推动了Agentic方案不断精度提升，但这类方案存在两个本质缺陷：

1、推理慢，难以反馈实时交互；

2、依赖于海外闭源大语言模型，推理价格昂贵且根基不稳；这好比在“沙堆”上攀高，看似进步神速但脚底松散。

**具身原生模型是否能脱离Agent取得有竞争力的结果？进一步，具身原生模型加上Agent能力是否能正交地提升？**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**02**

**世界动作模型的大反攻时刻**

Manifold AI认为物理世界会和数字世界一样，具有分层系统。LLM主导的深度思考能力会被内化进具身的System1，成为具备强泛化能力的本地系统。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=05e55068&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FXqAicMdcoiafOS2nhiaZjp8qeWhveVZ1pxLPGObHv8cJXBxzASlfewpsSSZiaiaKNrTrlyd9MjN5Irlk8epCbUB8rBgU3WtlPNNqYoGvSULrgj6c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

面向数字世界与物理世界的自进化训练框架

此次Manifold AI发布的世界动作模型WorldScape Policy 2.5-Preview正是新一代具备ICL能力的旗舰具身模型。**它不需要任何Agent辅助便取得了主榜第一的成绩**，并在记忆（Memory）类别中取得62.94分，成功率62.22%，展现了其在上下文学习与任务记忆方面的显著优势，能够利用历史信息跟踪执行进度，指导后续操作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6ed4fc0e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FXqAicMdcoiafNKznwloLXIiaib0wrO1gguwiaQIKITtOfJkZqAHdHIlEauy43NCKIzxcuI2gCDwUGWITM1X9CmSUlU1wjvR0NhPic52SXXA9rurXI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*RoboDojo 仿真评测记忆（Memory）专项排名*

值得一提的是，**RoboDojo-Agent近期更新了评测体系，而WorldScape R²SI提交一个月后，在新规方案中仍然排第一**，超过GPT-6 Astra、DeepSeek等知名模型。这证明了Agent和WAM可以解耦地提升，**据悉，Manifold AI还将在近期推出自主知识产权的Coding Agent，构建一整套的闭环系统。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e1247a14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FXqAicMdcoiafMvibiao0uhCKm1Nia7XVQNLockqFqEYL1tIzVPbyOGlkBsHVOk5LwaFia2aic7AzjQuECj59MiaKrsxwNnXUf6ClXic8uiaQNLIUmWyt0%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

*RoboDojo-Agent 榜单（Manifold AI模型在新规后保持第一）*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**03**

**长程一次示范、零样本推理**

支撑本次模型榜表现的重要技术之一，是上下文学习（In-Context Learning，ICL）。

今年 7 月，Manifold AI在WorldScape Policy 2.0中公开了上下文学习能力：模型**仅凭一次人类示范，就能学会新任务，整个过程无需更新模型参数**。对于多步操作，仅理解当前动作还不够。WorldScape Policy通过视觉记忆保留环境变化，通过事件记忆跟踪已完成的步骤，帮助模型在物体位置、姿态和任务状态发生变化后继续完成操作。

**到了WorldScape Policy 2.5-Preview，模型进一步学会结合自身执行进度，在完整示范中找到当前该参考的事件。**

一段示范里，同一只杯子被拿起两次，第一次放到左边，第二次放到右边。机器人看到的都是“拿杯子”，接下来该往哪边放，却取决于它已经完成了哪一步。WorldScape Policy 2.5-Preview 将一条完整示范作为任务输入，保留事件发生的先后顺序，再结合机器人自己的执行历史，同时判断下一步要做什么，以及该参考示范里的哪几秒。选中的片段随后成为世界动作模型的视觉参考。模型结合机器人当前看到的画面和自身状态，同时预测下一段机器人的动作和画面。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d787fcba&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafOYAL4ANVySNX2jcwGbF3HtZ2cG7wXW6X1FUsW2LCtq8tpfxuOMpPCXvU5DUlNBlgsD98wkt9Aw7Su09Lpj1n8pfnhkE6qgW6o%2F640%3Fwx_fmt%3Djpeg)

WorldScape Policy 2.5 的整体框架

**通常的数字金字塔是分层孤立的，Manifold AI有意识地构建了覆盖约****10,000****个任务、****10万****小时的跨层配对数据，来提升模型的上下文迁移能力。**这些数据包括了实采的人类第一视角、UMI、跨本体机器人示范、世界模型生成的人类演示片段等执行同一种动作的数据。

看实验结论。训练至25万步时，ICL（WAM）和VLA在已见任务上的成功率分别为88%和62%。差距在未见任务上进一步显现。ICL和VLA在未见任务上的成功率分别为66%和28%。其中，ICL较VLA高38个百分点。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f8752a1e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FXqAicMdcoiafOdHRCXspVW9KiaQDSmZkTykGMLsq9aVDEqzIwl176eKPXlqn4rUso8EQLSYibxsgDqJ9BPm9PKNicW6C23nxsEvjVYg4pY2RHQkA%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=be243ea2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FXqAicMdcoiafM2ia7pnBicna6iaeyGHCicSTUCRxOWOhd8mYLZuXgkvZic6tvO1mrvrUuq36eMyoibwB48oSd7WGibRb3YJO2kTv1hookKwZloAUp8g4%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

不同训练任务数量 ICL/VLA 模型成功率对比

从看懂示范，到记住进度，再到迁移经验，这套能力为机器人执行更长、更复杂的工序提供了技术基础。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7be1cdf7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafPiaRnEFx1dgd5ZKRaems2ja5eQctzXCTTjO44mFggU88KzNhYTaH6khdzHBfz95WfQYMXy0L6qZ8ibVMEF6W0k4d42VuO5suicxI%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

长程任务演示：机器人完成感冒灵冲剂冲泡

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**04**

**从1秒到40毫秒：**

**让世界动作模型打好工业节拍基础**

确定下一步做什么之后，机器人还需要及时生成动作。为此，Manifold AI进一步构建了面向端侧部署的Flash版本，通过因果结构适配与少步蒸馏，将联合教师模型的能力迁移到更高效的学生模型中。

从教师到学生，关键做两件事。一是调整思考顺序：通过流匹配训练，把视频与动作的双向反复推演，改为“先预测未来视觉，再据此生成动作”的因果结构。二是压缩思考步数：通过一致性蒸馏，视频去噪从16步减至1步，动作从16步减至1步或2步。

这一结构也让计算结果更容易复用。部署时，视频分支不再依赖待生成动作，因此动作细化可以直接读取缓存的视频特征，减少对视频分支的重复计算。机器人执行动作后，再根据真实观测更新后续预测，形成“预测—执行—观察—调整”的闭环。

在RTX 4090部署测试中，最终配置的每个动作块推理耗时已从约1秒缩短至40毫秒以内。更短的推理等待，让机器人能够更及时地响应物料位置和任务状态的变化，也为设备端的低延迟运行提供了基础。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fed75a4c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FXqAicMdcoiafMnYxK5nhTfdCJA6v3WXTCr3QOMfpgrG1vibDubiaic6ZoS1RyanEyZZ7SU6PAIHXoyPUvZBUg1Dns0KTiaf75eXNdfEiawqHgsicYPk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

WorldScape Policy 2.5 的 Flash 部署版本

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**05**

**榜单之外，物理AI开始创造生产力**

登顶是刻度，不是终点。从模型能力到工业级能力，还要经历跨本体适配与自适应复杂工况的关口。目前，基于WorldScape Policy、具备端侧部署能力的模型已应用于生产场景。

近日，**在某上市物流科技公司多步骤拣选场景上，Manifold AI向海外多国客户展示了模型的自主推理能力**。该场景难点在于“全方位的变化”：（1）物料的位置、朝向和堆叠状态不断变化；（2）飞梭机持续运转，光影、网络等关键物理条件持续波动；（3）操作员会在机器人操作途中手动加货拨乱物料。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b690d47f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNJyJtdzUibCyNKys7sZibjF7BjBiaVtMEhKfsaydl9bwAtYibUj4vfCRibX59L0EB3m3EhTm0ZiaMkhrWPn1Ue5fy3jr7I530f0eh6E%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*Manifold AI模型在工厂真实多步骤强泛化工序*

首台全新飞梭机落厂后，Manifold AI项目团队仅**用1周的时间**完成了方案设计-数采-后训练-上线，并交付了客户满意答卷：工作站稳态节拍约500件／小时、峰值680件／小时、持续运转3天0失误。**中国模型支持中国制造企业首次面向国际客户**展示了新设备无人电商拣选解决方案。

学术榜单衡量模型能力，工业场景检验工程价值，物理AI创造生产力的多方位考验，Manifold AI正一场场通过。

//

推荐阅读

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d4247582&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafNE7o06Xo0ibvq29OGFibgrq6oC23xMIiaSt3iayayVVibQKeS8Xsn3Id8c5PkoKpS1kMotSNSuKcSWs5EsAcmaiaFbhpicP7JiaqcMglc%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247747279&idx=1&sn=493f1d1bc13d8276d98f419ab70b2999&scene=21#wechat_redirect)

[登顶 RoboDojo-Agent，Manifold AI 流形空间给「机器人自进化」技术路线立标杆](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247747279&idx=1&sn=493f1d1bc13d8276d98f419ab70b2999&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=66762346&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FXqAicMdcoiafNRNxVibL2BGXfET5RJKYtrN8mTW2IyJIfk9vSQ67zlT2ZzicBVFr3f97jID1BYUHaj2Rmqia3zt5CibJwfvrKWAvK4ZH4EpMOuNyE%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247750280&idx=1&sn=f9b4a1da5c244f68c09fae291c482be0&scene=21#wechat_redirect)

[高交会上的具身企业们，都在认真谈生意](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247750280&idx=1&sn=f9b4a1da5c244f68c09fae291c482be0&scene=21#wechat_redirect)

# 未经「AI科技评论」授权，严禁以任何方式在网页、论坛、社区进行转载！ 公众号转载请先在「AI科技评论」后台留言取得授权，转载时需标注来源并插入本公众号名片。

[阅读原文](https://robodojo-benchmark.com/leaderboard#robodojo)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=0cbe5b69&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA5ODEzMjIyMA%3D%3D%26mid%3D2247750349%26idx%3D1%26sn%3D1ceb5ce35423b307e866dd7b5dc545d6)
