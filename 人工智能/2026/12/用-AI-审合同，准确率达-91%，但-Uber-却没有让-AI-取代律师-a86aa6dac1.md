---
title: "用 AI 审合同，准确率达 91%，但 Uber 却没有让 AI 取代律师"
source: "InfoQ 中文"
category: "人工智能"
score: 76
published: "2026-12-05T11:37:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298691&idx=3&sn=528486af62ed8f5a8e81670ca56712c7"
tags: ["Uber法务Agent", "RAG", "91%准确率"]
---

# 用 AI 审合同，准确率达 91%，但 Uber 却没有让 AI 取代律师

Uber法务合同修订智能体结合RAG与规则引擎，将合同审查时间缩短20%，决策准确率达91%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298691&idx=3&sn=528486af62ed8f5a8e81670ca56712c7)

## 内容

InfoQ 2026-12-05 11:37 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=56f7574e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgTZspKHLH8Y6TRe3yqqq53ibQtRYEADPWOemEOcTbHNb7OxJZyHyVXgUaPYhJRmWIOlia0U7FNvdsJ0lNiaqicjM4B6APyfw9GXPc%2F0%3Fwx_fmt%3Djpeg)

Uber 法务 AI 智能体结合规则与 RAG，将合同审查时间缩短 20%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 ｜ Leela Kumili

译者 ｜ 田橙

Uber 表示，其法务合同修订智能体将平均合同审查时间缩短了 20% 以上，AI 生成决策的准确率达到 91%。该智能体集成在 Microsoft Word 中，利用检索增强生成（RAG）、律师的历史反馈和确定性规则，分析合同修改建议、评估法律风险，并推荐符合政策的应对方式。律师仍然负责审查并批准其建议。

该智能体会识别外部合作方提出的修改，理解其意图，将变更与法律政策进行比较，并建议接受、拒绝或修改相关条款。它还会生成评论，解释推荐理由，并标记需要进一步审查的变更。Uber 于 2024 年初开始开发第一代系统，并于 2025 年在法务团队中进行试点。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=914903ce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNhuERmFwOjVaWsqUXaQiaQkgZZkeHzt0hjfcDKrK8JNxibAELiaQeL7lCdugLNTKqXg1yIoSked5jaaDJyMXVFTCSGHRpztPcq1js%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

法务合同修订插件／智能体的高层工作流 （来源：Uber 博客文章）

最初的 RAG 实现会从法律操作手册中检索相关内容，用来指导语言模型生成回复。然而，该系统在语义检索准确率、谈判语气以及现有示例没有覆盖的场景中表现不佳。随后，Uber 增加了一套反馈循环，用于记录律师的决策、推理过程和最终修改后的文本。

这一变化使智能体能够检索相似条款过去的处理方式，而不再只是参考此前的建议是被接受还是被拒绝。在运行时，相似度搜索和元数据过滤会将数千条历史交互缩小至约 20 个候选项。第二个基于语言模型的过滤阶段会进一步评估它们的相关性。系统采用指数衰减加权，并将当前可配置的半衰期设为 365 天，从而在保留较早示例的同时，优先使用近期决策。这套实现还允许领域专家控制措辞和谈判风格。

Uber 工程团队在其 LinkedIn 帖子 中这样描述这项挑战：

> AI 如何在让律师继续掌握控制权的同时，简化重复性的合同审查工作？

法务团队负责定义所需的语气和风格，工程师则维护提示词结构与应用工作流。该架构包含一个使用 React 和 TypeScript 构建的 Word 插件，以及一个通过 LangGraph 编排的 Python 后端。多个并行工作流节点分别负责意图识别、风险评估和政策查询。OpenSearch 用于存储向量化的法律规则和历史反馈，Redis 则维护后续问题所需的会话状态。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a39da482&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNjUHemdkJq0bQcQswkibyziam4ynCudBKgNdw1scmo5WhWJfzqKCwBvxdqkeJJ7O3MIhn7MoCWx3RjKcYudTZggLvZ0rnmYow3TA%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

法务合同修订智能体的系统架构（来源：Uber 博客文章）

确定性规则引擎负责强制执行不可协商的法律要求。当存在匹配规则时，它会覆盖模型给出的建议。语言模型则负责需要结合上下文进行解释的任务，包括条款建议和谈判语气。最后的验证步骤会根据检索到的规则检查生成的回复。

Uber 还在探索 Claude Code 和 OpenCode 等智能体框架，以及用于组织和自动化各类智能体 AI 工作流的 Skill。团队计划研究法律本体和知识图谱，用来表示法律概念及其关系，为更加一致的解释和推理提供语义基础。

原文链接：

<https://www.infoq.com/news/2026/11/uber-legal-redlining-agent/>

声明：本文为 InfoQ 翻译，未经许可禁止转载。

点击底部********阅读原文********访问 InfoQ 官网，获取更多精彩内容！****

**END**

**转发，点赞，在看，安排一下？**![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=07743c14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FhLLZnAbUwNhPfdsLSlEjrQ4AWIhsrln2InLuwekX9d6o25MY7FJiay5cHOGeLxj2KE4PnNtzA5CojibEAkY73WfPywThWOU8Q5xjGsazuoRLc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D9)

今日好文推荐

[突发！Anthropic、OpenAI等八大科技巨头罕见联合声明，HTTPS、SSH背后加密方法恐被破解](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298540&idx=1&sn=29abb55a789a2b9ea655d6928ce81972&scene=21#wechat_redirect)

[再吹安全就不礼貌了：连Rust都没兜住，大厂抢卖AI修复生意](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298478&idx=1&sn=982305f552d8ac09e77560789fdc58ed&scene=21#wechat_redirect)

[那个狂了一辈子的美国天才黑客，向 AI 认输后，转头把梁文锋夸上了天](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298430&idx=1&sn=ba1c5e825417bccd48eced5855863970&scene=21#wechat_redirect)

[黑粉头子都表示“Gemini真香”，DeepMind 后训练掌门人揭秘：10 万人肉实战喂出的谷歌翻身仗](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298394&idx=1&sn=c0b5f2f8eaf3170b91d334827a730412&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=92330927&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D5)

[阅读原文](https://www.infoq.cn/article/jPEVgYp84FdlYz3kpuTX)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=6da31f87&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651298691%26idx%3D3%26sn%3D528486af62ed8f5a8e81670ca56712c7)
