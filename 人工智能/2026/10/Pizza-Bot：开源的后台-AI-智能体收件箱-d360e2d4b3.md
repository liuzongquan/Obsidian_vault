---
title: "Pizza Bot：开源的后台 AI 智能体收件箱"
source: "InfoQ 中文"
category: "人工智能"
score: 75
published: "2026-10-22T16:57:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295776&idx=4&sn=2ddc9e7cb37fd02a65140f3034067c8f"
tags: ["Pizza Bot", "开源", "AI智能体收件箱"]
---

# Pizza Bot：开源的后台 AI 智能体收件箱

AWS团队开源自托管应用Pizza Bot，让AI智能体后台执行任务并通过收件箱界面返回结果。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295776&idx=4&sn=2ddc9e7cb37fd02a65140f3034067c8f)

## 内容

InfoQ 2026-10-22 16:57 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fab0904d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNhfUhTCQED8nJwicZ2CUjffmMDUeAGicFtlbEwd3XOsS1lbjopFNoN3fDPW5hIEibxfGCEnotyEKP9nHmgtZ6Q0dLNtZe18FLelJE%2F0%3Fwx_fmt%3Djpeg)

亚马逊云科技团队开源自托管应用 Pizza Bot，可让 AI 智能体后台执行任务并通过收件箱界面返回结果。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 ｜ Renato Losio

译者 ｜ 明知山

亚马逊云科技的一个开发团队 最近开源了 Pizza Bot，一款自托管应用程序，旨在让 AI 智能体在后台运行任务，并通过收件箱式界面返回结果。智能体可以执行定时任务或 Webhook 触发的任务，将任务委派给专门的工作节点，并在需要时暂停，等待人工批准。

Pizza Bot 提供了一个类似电子邮件的收件箱，用于管理长时间运行的 AI 智能体工作流。该工具采用 Apache 2.0 开源许可，基于客户端 / 服务器架构，用户无需持续监控即可委派复杂任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aa72b113&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNgRicQ1l6HjaeQHcA46jEJwoZHe7JywjT5gYIrqcx9WGSs7aG25Tem3B3yBYtMpUUmXwcZs7MrvicMDDrgq4F7FCRZjywoZzN1uI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

来源：AWS 博客

项目作者称 Pizza Bot 是一种“保留开发者细节，省去繁杂冗余”的方案，它支持多种模型厂商、MCP 服务器和智能体技能，同时将数据和智能体状态保留在用户的机器上。亚马逊云科技首席技术专家 Joseph Dolivo 和 解决方案架构师 Igor Fil 用收件箱的类比解释其设计理念：

> 你不会发送一封邮件后就坐在那里盯着发件箱直到收到回复。Pizza Bot 采用邮件客户端式的设计，也是出于同样的原因：一条对话线程代表一项可以回头处理的工作，而不是需要你全程守候的会话。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=75d45483&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNj27Z26xKpFEzYPqO4SxMuBD9bkXr7HCK7slKp05Uz0mYEaHxRx08xuyj1O0Aag3zapm36MkOiaZFFG4Z7zg1EPDrRSj5AlUc3A%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

来源：AWS 博客

该设计基于四项需求：智能体可检索多个信息源、在后台运行、执行重大操作前请求审批，以及任务完成时通知用户。收件箱将工作归类到“全部”、“未读”和“待处理”队列；活动面板展示委派给专业智能体的任务及其进度。

Pizza Bot 在用户可控的本地文件夹中持久保存智能体的状态、对话线程、检查点、附件和日志，仅向配置好的模型厂商以及显式启用的 MCP 服务器发送数据，凭证存储在操作系统的密钥库中。Dolivo 和 Fil 补充道：

> 你可以控制哪些数据可以离开本机。Pizza Bot 会向你选定的模型厂商发送提示词与附件，向你启用的 MCP 服务器发送工具调用请求。这些服务器可以代表你执行操作，安装时请牢记这一点。

在 LinkedIn 上，Dolivo 承认取这个名字直接致敬了亚马逊的 双披萨团队，并介绍了项目早期历程：

> 2025 年 4 月，我启动了一个业余兴趣项目，名叫“JoeBot”，用来自动化枯燥、重复的客户关系管理（CRM）日志记录工作。如今，这个想法已经发展成规模大得多的项目（……）它在技术用户手表现很好，而非技术人员一听说这个项目，也想参与使用。

在 Hacker News 上，项目作者表示他们的灵感来自 LangChain 的 一篇关于“环境智能体”的文章。早期反馈整体非常积极，大家重点认可它的 异步收件箱模型 和本地优先架构。然而，一些 Hacker News 评论者在赞扬该项目的同时也提出 质疑：目前已有多款同类工具，这个开源项目能否复刻让内部版本取得成功的技能与集成生态。

Pizza Bot 是一个社区项目，非 AWS 官方服务，因此不提供 AWS 支持或服务级别协议。开发者需要自行负责维护运行、备份和版本更新。

查看英文原文：

<https://www.infoq.com/news/2026/10/pizza-bot-ai-agents/>

今日好文推荐

[PostgreSQL 19 发不出来？AI“找茬”太快，人类修Bug的速度跟不上了](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295578&idx=1&sn=b05f2a7c8a544e9293c746d9c3788e89&scene=21#wechat_redirect)

[PingCAP 遭大规模数据泄露！黑客声称窃取 10.6TB 数据，涉及 18 万条组织记录](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295551&idx=1&sn=64b4e33bd21b374f8a213b5e11cdad6e&scene=21#wechat_redirect)

[代码迁移准确率从 5.4% 飙至 97.9%！OpenAI 挑战 COBOL，几十年的老系统真能交给 AI 了？](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295538&idx=1&sn=7ce55394b23b1500735fb3f5934812e7&scene=21#wechat_redirect)

[刚刚，DeepSeek开源最新推理框架：单集群日吞吐155万亿Token，KVCache可保存7天](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295475&idx=1&sn=1c32017994ba12f1e340cabbe3cf1933&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f2b6d4f8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D1)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=9d5b573b&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651295776%26idx%3D4%26sn%3D2ddc9e7cb37fd02a65140f3034067c8f)
