---
title: "智元开源机器人记忆框架：准确率超GPT-6.1，调用耗时降92%"
source: "AI前线"
category: "人工智能"
score: 80
published: "2026-12-03T18:55:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669973&idx=1&sn=e70047f3c449af1e9156da9287fc8ca3"
tags: ["智元LIFE", "具身记忆", "耗时降92%"]
---

# 智元开源机器人记忆框架：准确率超GPT-6.1，调用耗时降92%

智元开源终身具身智能框架LIFE，在记忆问答测试中得29.5/30分，任务耗时较Codex Agent降低约92%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669973&idx=1&sn=e70047f3c449af1e9156da9287fc8ca3)

## 内容

原创 飞野、青和 2026-12-03 18:55 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bfb7f5ec&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlYDricib2fsm4Mxx2zicGFibzqsU3C08tupeqRhU7Z29gCGyr6VpJN0ib5MUuLKjPupGV9qf9fu8XHK5JOL58JPpibbs4LZlaxLBicYoaRSoEjB5Cg%2F0%3Fwx_fmt%3Djpeg)

让机器人把工时转化为经验

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a9afb100&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlYDricib2fsm4SUDvbQQm6MutbkaOBfWOG9ibmfUD6Gw2yiaLCc4K0IErRnYrekoKPKN4CegDT7dq36jTnRKMFvk5IakuuEDwbrib5X1JjZkibUD4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

作者 | 飞野、青和

编辑 | 四月

一台机器人上岗工作1000小时之后，除了硬件损耗，能比刚出厂时多些什么？

对于人类而言，**工作时间往往意味着经验积累**。熟悉工作环境、记住物品的位置、掌握处理特殊情况的方法，都能让下一次任务完成得更快。但对于机器人而言，**完成任务和积累经验，仍然是两件不同的事**。

比如，一台机器人在办公室工作了一天，见过谁、经过哪些地方、哪些物品被移动过，这些信息在当时可能与任务无关，**却可能成为几小时后执行新任务的关键依据**。再比如，机器人花费大量算力探索出一种解决问题的方法，下次遇到类似问题，能否直接复用，而不是重新推理？

智元最新开源的终身具身智能框架 LIFE，瞄准的正是机器人部署之后的记忆积累与经验复用问题。

在一项基于机器人全天第一视角录像构建的记忆问答测试中，LIFE 取得了29.5/30分的成绩，平均任务耗时80.6秒。相比之下，搭载 GPT-6.1-sol、从原始录像等材料出发的 Codex Agent 得分为24/30，平均耗时961.5秒。

**在这一测试中，LIFE 不仅取得了更高的得分，任务耗时也减少了约92%。** 即便让 Codex Agent 使用同样预先构建好的记忆，LIFE 在任务耗时上仍有约85%的降幅。

这背后的关键，并不是让机器人拥有一个更强大的问答模型，而是重新设计机器人观察环境、存储记忆、调用信息以及复用经验的方式。

当具身智能开始从单次任务演示走向长期部署，机器人能否将使用时间转化为有效经验，也将成为衡量其生产力的一项重要指标。

记住并不简单

从两个官方给出的完整实测案例中，可以看出记忆对完成任务有多么关键的作用。

第一个案例，用户请机器人帮自己取回水杯。桌面上有许多杯子，用户没有说明颜色和位置。机器人需要从过去的观察中确定哪个是用户的水杯，再找到它。

系统先根据此前人与水杯的关联识别目标，查到它最后出现在茶水间的长桌上，并调出对应画面。机器人随后前往茶水间，确认杯子仍在桌上，完成抓取，再把水杯送回用户手中。

**如果没有一套准确，高效的记忆存放和检索机制，这样的任务之前机器人要么完不成，要么耗时极长。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b51575ba&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FlYDricib2fsm799CsesY5ia89uDvUFpyUWeOjSHKIa52hEM8E2a4o0V13Ms2o3OMy4JnZ1zMc7HSH87uLXNwdbG8wgmKcLxucbgTgFg1mLd9icA%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

机器人调取目标水杯的历史位置；节选自官方演示

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4adca997&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FlYDricib2fsm6G6IMJ6icM2uobcGpf5FBLMFYCKbWZEqaX9AiaqfTwxdVoI0tZ95UzQoJ0mMq0pq0wTrHph6C3XlsqLqH6yGGFn5Vv4YPbuVDibY%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

机器人到达现场，确认并抓取水杯；节选自官方演示

第二个测试中，用户询问自己的外套最后出现在哪里。LIFE 查到外套最后出现在茶水间的椅背上。用户继续追问当时的画面和机器人所在位置，它便调出历史图像，并返回拍摄时的精确位置和朝向。这表明，LIFE系统提供的回答不单是文字描述，还可配合记忆画面还原出可靠的位置线索。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e3aa7124&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlYDricib2fsm7bcg0m4INvWNZJY5uTXhGF8TR84r68Ve8XLdb03VFMiceNsoBibAWickexH7psDF5Cibh85ib7PJJP1qL33TfmR9BQG051niaY3BW0Y%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

为了检验机器人能否利用一天的经历回答问题。团队在真机远征 A3 Ultra上测试，在办公楼连续采集一天的第一视角录像。团队随后离线回放录像并构建记忆：系统选出 256 个观察窗口，最终保留 1296 张关键帧，供后续问题调用。

团队围绕当天的人、物、时间和位置设置六道问题。作为对比的是两个配置OpenAI第一梯队模型 GPT-6.1-sol的Codex Agent。

这些问题并非只看机器人能否认出眼前的物体。例如，找外套时，用户先问最后在哪里见过外套，再追问当时的画面和机器人的位置。回答需要把地点、历史画面和拍摄位置关联起来。

对比结果如下：

* **LIFE：**29.5/30 分，平均回答时间 80.6 秒。
* **Codex B：**拿到相同已构建记忆，28.5/30 分，平均 554.7 秒。
* **Codex A：**从录像等原始材料出发，24/30 分，平均 961.5 秒。

**与从原始录像等材料出发的 Codex A 相比，LIFE 的回答用时约为其十二分之一，并实现了更高的正确率**。其中 LIFE 提前使用了构建好的记忆，Codex A 则直接使用录像等原始材料；计时只覆盖回答阶段，LIFE 的记忆构建不计入其中。

放到在实际使用中，LIFE1分多钟的回忆用时，和Codex 短则9分钟，长至16分钟的用时，用户的使用体感会差别巨大。

观察-判断-记忆：复用的完整链条

这套系统是如何做到高效且准确的处理这些记忆的呢？智元远征研究团队在论文中，介绍了 LIFE 系统的构建。论文标题为 《Learning to Live: A Step Toward Lifelong Embodied Intelligence》 。 其中包含4个关键组件：

·**智能体**：负责理解需求、推理和调用工具，

·**RoboBeats决策模型**： 持续筛选观察，

·**Plastic Memory 记忆系统**：保存经历，

·**EDM 探索—提炼—挂载机制**：把解决问题时探索出的方法提炼成工具，供下次复用。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a9ff29a5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlYDricib2fsm4QXFmUNO8CL0COaB11cYvNktPlm1VyT9a3L80gcBBBkXSP9C7lffSIeFXcvhYyJb0ia7Z2F5DPjibNhmxia8uOBQgBkFZXRhSIJA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

以寻找外套为例，这套系统的工作可以分为三步：

1. 筛选观察：机器人经过茶水间时，RoboBeats 从持续画面中筛出值得记录的环境变化。
2. 保存线索：记忆系统将选中的画面与时间、地点等信息保存下来，供后续检索。
3. 提问时调用：用户问起外套后，智能体根据问题检索相关记录，调出此前的画面和其他信息，组织成回答。

下面展开介绍各模块的原理。

**RoboBeats决策模型**：LIFE系统首先要应对的问题是持续观察的成本。如果日常记录时，让大模型对每一帧都生成一段完整描述，会不断消耗很高的算力。但如果不这么做，只在用户提问时才看眼前的画面，又会错过之前的关键事件。LIFE框架中，使用**一个小的决策模型RoboBeats 把“是否值得进一步处理”单独做成一个轻量判断流程。**

它有两类工作状态。有任务时，它追踪智能体指定的条件，例如物品是否已经抓起。没任务的时间，则持续探测值得记录的新事件。它直接判断条件成立的概率，不逐帧生成文本回答。

按照官方测试，在单张 RTX 5090 上，RoboBeats-2B 处理一帧新画面仅需 75 毫秒。即使同时跟踪 16 个条件也仅需 77 毫秒。这意味着每秒即可处理13帧画面，可以应付持续记录的视频流。 RoboBeats 与近期受到关注的 Jev 决策模型相近，在机器人这个算力、电力紧张的场景下，决策模型的独特优势体现得很明显。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=421c46b7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FlYDricib2fsm5ZHabiavrvRFGKd0abrFibkS2gYkS0VLWBQoF7MdwTvGq0vCvYlX2e0Tibiajj54a1Yj7cpKv2OpVrVbVFDQUczZDic9uWJFqjBckY%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

官方展示了电梯、交谈和交接物品等场景中的条件触发

**可塑性记忆**：找到了关键时刻，下一步是留下什么样的记忆。只存文字摘要，会把当时未注意的细节一起丢掉。**可塑性记忆（Plastic Memory）模块将原始画面和当时的理解分开保存。**选中的图像保留丰富细节，结构化记录则记下时间、位置、人物、物品等检索线索。

比如经过一扇门时，系统可能只记录了位置。之后用户要找某个房间，LIFE系统还能从可塑性记忆里重看那张照片，读出门牌。这样，早先留下的画面可以服务记录时尚未预料到的问题。

**EDM经验复用**：再下一步是把一次探索变成下次可用的方法。LIFE 使用探索—提炼—挂载机制（Explore–Distill–Mount，EDM）：现有工具解决不了问题时，让编程智能体探索办法。**找到有效的方法再经过提炼和验证，注册为后续可调用工具。**

例如，用户拿着一张照片问“这样的电话亭，以前见过几个”，系统除了检索相似图像，还要识别多张照片是否拍到了同一个地方。EDM 将检索、核对与去重的方法整理为工具，后续遇到相似问题可以直接调用。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2c5ccb3e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlYDricib2fsm6T3RZM4a420XC8rUKeKNmsQcCwHSo6xl577knaB2kSZtZQTARmJ7XdDclVH7poewibzacUhvFy7sR81g0HLDFBUpib0ibpHRzh0E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

EDM 将检索和去重方法整理为可重复调用的工具。图源：LIFE 论文

除了整套系统的记忆问答，团队还分别测试了观察筛选与工具复用。

筛选测试回答的是，限定保留同样数量的画面，怎样选才更有效？团队构建的 SSS-Bench 包含来自 171 段源视频的 618 道问题。考查事件发生时间、先后顺序以及人和物的变化。

在相同写入预算下，使用相同问答模型，均匀采样的准确率为 46.5%，使用RoboBeats-2B决策来采样，最终准确率为 60.5%，提高 14 个百分点。它证明**有限的记忆容量里，围绕事件选出的观察，更能留下之后用得上的信息。**

对于工具复用系统 EDM 也有对应的测试。团队先构建工具，再将工具冻结，然后用另一批查询问题作为测试。在 FindingDory 测试上，加入完整 EDM 后，成功率从 37.5% 升至 65.8%。这组实验检验了方法在新问题上的复用价值。

出货第一之后，走向长期上岗

把这套新开源的 LIFE 系统放回智元的业务版图，更能看到它的重要价值。根据 Counterpoint Research 的统计，2026 年上半年，智元人形机器人出货约 9700 台，位居全球第一，份额超过 43%。当机器人离开实验室，进入更多差异化且持续变化的场景中，部署之后能否持续适应现场，成为一个关键问题。

智元的三条产品线分别面向不同场景：**A 系列为全尺寸人形机器人，G 系列侧重工业作业，X 系列则是较小型人形机器人，覆盖表演、商业互动和科研教育等场景**。LIFE 此次一天记忆实验使用的真机是A系列的远征 A3 Ultra。如果未来应用到接待或服务场景，机器人记住见过的人、物品及环境变化，可帮助它更好地回应后续需求。

据《科创板日报》对今年 4 月 APC 2026 的现场报道，智元创始人、董事长兼 CEO 邓泰华提出，在公司成立第五年冲刺百亿元以上营收，第八年冲击千亿元以上营收。他对机器人创造生产力的描述，包含自主工作、运维、补能，以及尽量减少人工干预。

从这个目标回看 LIFE，它探索的是部署之后的知识积累。机器人经过一个地方、见到一个人或物品、解决过一次问题，这些经历能否继续为下一次工作提供参考和方法。这种**使用时间向经验的转化率，是从交付硬件走向长期上岗的一项核心考验。**

智元的另一套方案，还把模型的迭代延伸到部署阶段。10 月 29 日发布的 GO-3 Preview 是具身基础模型，与后训练系统 Genie Evolver、具身智能体框架 Genie Master 共同覆盖预训练、后训练和实际部署。官方介绍强调，要让机器人通过真实工作继续改进能力。而LIFE 系统的持续观察、记忆与工具复用，遵循的是同样的思路。但智元目前尚未透露，LIFE 与 GO-3 这两套框架会如何集成协作。

论文提出，未来要进一步连接持续感知、记忆、长期目标和自主行动。团队提出，多日在线部署、现场提问与动态仿真，可能有助于检验它在开放环境中长期积累和使用经验的能力。

**要想走向更多高价值场景，机器人必须要完成从做好一次任务，向长期持续工作的跨越。**智元LIFE 系统交出了自己的答案，也用这套开源架构和模型，为行业指出了一个清晰的方向。

声明：本文为 AI 前线原创，不代表平台观点，也不构成投资建议，未经许可禁止转载。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=d0786fe9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlYDricib2fsm6Ov6ycowlwSMYKSF0gczsV8chMuI7AvT7ZK4YdFnhyJt5pZicSZpz1XYPlBaBHhnzQyftQIiaUF8micZSkfkichGhFibpACMIElicCo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D3)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=4300dde7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlYDricib2fsm6G04plWa5tESlNeO9fDHgiarFtDdIJXvBlofwnHgTCMFTs4ySpydxWfmzPpcI60wkibNSpmS4oF8ia6nibwwviaUog6lNL9SjibJmqY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D8)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=1c84391f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlYDricib2fsm6Y6icHKwyyHLYX3b7yKX8zHTRYJonbdGHnMqNB8uf6awQZ8ZzjruWFjPQ80CwOHVgWriafW0x1pOpgBWicCD95Lb98OjicicQ3cjrM%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D2)会议推荐

12 月 18–19 日，AICon 全球人工智能开发与应用大会・北京站将在北京新云南皇冠假日酒店举办。大会以探索 AI 应用边界为主题，设置 13 大专题、近 60 场演讲，覆盖 Multi-Agent 协作、智能体评测与安全、推理与算力调度、知识工程、AI 软件交付、自进化系统与组织重构等核心议题。多位来自头部企业、高校与科研机构的技术大咖将齐聚现场，结合真实生产环境的一线实践，共同探讨企业把任务、权限和责任交给 AI 之后，如何建立持续创造价值的生产体系。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=dfee5dae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlYDricib2fsm4riaibDz7erVawUp7kCx1QJv4FmVmKto5tR1GtBhILkgzdh2x92ZaA4mMG2Bia1jxVbIempcdqpx8qeRd3CnibdYPKWgpoQcQ22cc%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D3)

今日荐文

[突发！Anthropic、OpenAI等八大科技巨头罕见联合声明，HTTPS、SSH背后加密方法恐被破解](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669950&idx=1&sn=5f18fcec67a29169e438b53f241e3836&scene=21#wechat_redirect)

[一人可带20个Agent、关掉电脑继续干活：阿里Qoder发布QBot与Forge模式](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669950&idx=1&sn=5f18fcec67a29169e438b53f241e3836&scene=21#wechat_redirect)

[“大多数在岗机器人都是负资产！”从终身教授到具身创业者，张巍直面三大终极拷问](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669886&idx=1&sn=dd4dcf74049f06fb78dece2be05a037d&scene=21#wechat_redirect)

[OpenAI和Anthropic底层架构接近Kimi，后训练全靠30人熬夜打补丁｜前核心研究员万字揭秘](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669876&idx=1&sn=217c1c9f73cbd4742791764f31017b5d&scene=21#wechat_redirect)

[刚转投 OpenAI，Claude Code 前核心成员反思：过去一年，我对 AI 编程的很多判断都错了](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669857&idx=1&sn=fa101edade1cb5631a9c5d0db05a0662&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=d95b2fe8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZBjVrHIdkOnuwJnWZEgj3C0zJnf1iaYSvWWIkchT1kR9m13cSrszq2icExufMBR3wanOGRM3glOY8Z5RribVVsMUA%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D2)

你也「在看」吗？👇

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=3dd71204&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU1NDA4NjU2MA%3D%3D%26mid%3D2247669973%26idx%3D1%26sn%3De70047f3c449af1e9156da9287fc8ca3)
