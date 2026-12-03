---
title: "Anthropic 详解 Claude Code 如何利用 AI 实现代码评审自动化"
source: "InfoQ 中文"
category: "人工智能"
score: 80
published: "2026-12-03T21:08:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298550&idx=3&sn=b78bd876395a00a11f310621c6ca924e"
tags: ["Claude Code", "代码评审", "多Agent验证"]
---

# Anthropic 详解 Claude Code 如何利用 AI 实现代码评审自动化

Anthropic介绍Claude Code团队多层自动化评审流程，一轮通过率从65%升至78%，回滚比例下降超40%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298550&idx=3&sn=b78bd876395a00a11f310621c6ca924e)

## 内容

InfoQ 2026-12-03 21:08 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=955c99f0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNj8NWogl35jPp990G32xuCrs2dYpFL5vBiapuZuCXJuRWcLUicRSKBKIuQ3Sj5wGpw60GEEXoibQk0DsfaMHsfqeqlKkdIwg6gyck%2F0%3Fwx_fmt%3Djpeg)

随着 AI Agent 越来越多地参与代码库开发，Anthropic 近日介绍了 Claude Code 团队的代码评审流程。这套流程结合了多层自动化验证、AI 辅助代码评审以及基于风险等级的人工审批，该流程是为减少人工评审时间，同时避免回归问题和生产环境事故增加。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 ｜ Robert Krzaczyński

译者 ｜ 马可薇

随着 AI Agent 越来越多地参与代码库开发，Anthropic 近日 介绍了 Claude Code 团队的代码评审流程。这套流程结合了多层自动化验证、AI 辅助代码评审以及基于风险等级的人工审批，该流程是为减少人工评审时间，同时避免回归问题和生产环境事故增加。

Addy Osmani、Morgan Westlee Lunt 和 Qing Wang 介绍了团队如何随着 AI 生成代码数量的增长，不断调整代码评审流程。从 6 月到 9 月，Claude Code 代码仓库中合并的 Pull Request 数量增长了一倍以上，而需要通过 Revert 撤销的变更比例则下降了 40% 以上。

团队不再主要依赖传统的逐行代码审查，而是将大部分验证工作提前到开发流程的早期阶段。在创建 Pull Request 之前，Claude 会运行测试、构建流程和代码检查工具（Linter），同时由另一个独立的 Agent 在全新的上下文中审查代码变更。

随后，每个 Pull Request 都需要通过多项自动化检查。由 Claude 驱动的评审 Agent 会检查代码变更中可能存在的 Bug，多个 Agent 会分别对发现的问题展开独立调查，再由另一组 Agent 验证调查结果。如果安全评审发现的问题尚未解决，也可以直接阻止代码合并。

这种做法也引出了一个值得思考的问题：随着 AI 参与代码评审，软件工程、测试和质量保证（QA）之间的职责边界是否正在发生变化？正如一位评论者 所提出的：

> 所以，现在代码评审正式等同于测试了吗？代码评审机制是不是应该由 QA 团队负责？QA 团队还有存在的必要吗？

人工参与程度取决于代码变更的风险等级。对于低风险修改，例如文档更新或通过 Feature Flag 隔离的内部功能，可以不需要人工审批。中风险变更需要一人批准，高风险变更需要两人批准。对于 CI 工作流等特别敏感的领域，则始终需要人工监督。

团队还引入了一些机制，避免自动化评审产生过多反馈。每个评审流程最多进行三轮，之后会要求代码作者重新考虑实现方案。后续评审则主要关注新增的代码变更，而不是反复检查整个 Pull Request。

这些调整提升了代码评审效率。根据 Anthropic 的数据，内部 Pull Request 在经过一轮评审和修复后即可通过的比例，从 65% 上升至 78%。与此同时，需要经过五轮或更多轮评审的比例，从 8.9% 降至 1.5%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=92c7d572&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNg1h2DZhdVSR8ibyKyfXiaDvtFHQb6cMF9RSfAbdzWkevDLHRRk7IouDSnibOjaV1n1HDHCWAgU9hFUZuN2lnsZicR1fynUjAQcq6k%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

来源：Cloude.dev

不过，架构决策、产品方向、高风险变更以及最终结果仍由人工评审人员负责。团队还特别强调，负责指挥 AI Agent 的人员，仍然需要对 Agent 生成的代码承担责任。

Anthropic 的这套方法并不局限于代码评审本身。合并后的代码变更通常会先通过 Feature Flag 控制发布，在内部完成测试后，再逐步向用户开放。此外，生产事故和被回退的代码变更也会被纳入不断扩充的评估数据集，用于衡量和改进自动化评审 Agent 的表现。

这套方法的核心思路是：代码评审应该围绕代码变更引入的风险展开，而不是以人工亲自阅读了多少代码作为衡量标准。随着 AI 生成代码越来越普遍，Anthropic 的实践表明，工程团队可能需要重新思考自动化验证与人工监督之间的职责分配和协作方式。

声明：本文为 InfoQ 翻译，未经许可禁止转载。

点击底部********阅读原文********访问 InfoQ 官网，获取更多精彩内容！****

**END**

**转发，点赞，在看，安排一下？**![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=07743c14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FhLLZnAbUwNhPfdsLSlEjrQ4AWIhsrln2InLuwekX9d6o25MY7FJiay5cHOGeLxj2KE4PnNtzA5CojibEAkY73WfPywThWOU8Q5xjGsazuoRLc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D9)

今日好文推荐

[黑粉头子都表示“Gemini真香”，DeepMind 后训练掌门人揭秘：10 万人肉实战喂出的谷歌翻身仗](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298394&idx=1&sn=c0b5f2f8eaf3170b91d334827a730412&scene=21#wechat_redirect)

[DeepSeek 开源昇腾生产级推理代码：三步走通国产算力闭环，正逢英伟达收紧全球合规准入](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298357&idx=1&sn=c5a9ccc829577b09a93f2188bd68a557&scene=21#wechat_redirect)

[影视飓风给大模型出了一道调色题，11 个顶尖模型集体翻车](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298340&idx=1&sn=3b30428cc9db25eafa33943a68261650&scene=21#wechat_redirect)

[快了 3 到 10 倍，但“Cursor”没了：马斯克把最受程序员欢迎的名字改成了 Grok Build](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298313&idx=1&sn=7a506258d7c8f5421ee32042f9471bd8&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=1c9f7d55&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D9)

[阅读原文](https://www.infoq.cn/article/RyGJNOKyhxROuw17mjb8)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=554bfebf&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651298550%26idx%3D3%26sn%3Db78bd876395a00a11f310621c6ca924e)
