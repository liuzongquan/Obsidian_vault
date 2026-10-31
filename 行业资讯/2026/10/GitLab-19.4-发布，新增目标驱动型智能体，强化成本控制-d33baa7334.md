---
title: "GitLab 19.4 发布，新增目标驱动型智能体，强化成本控制"
source: "InfoQ 中文"
category: "行业资讯"
score: 74
published: "2026-10-31T13:54:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296315&idx=3&sn=ffa53f028f784343b6b1e6b81d7b48bc"
tags: ["GitLab 19.4", "/goal命令", "Kimi K3"]
---

# GitLab 19.4 发布，新增目标驱动型智能体，强化成本控制

GitLab 19.4 为 Duo CLI 增加目标驱动 /goal 命令，托管 Kimi K3、MiniMax M3、GLM 5.3 三款开源权重模型，并扩展 MCP 工具与 AI 成本控制。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296315&idx=3&sn=ffa53f028f784343b6b1e6b81d7b48bc)

## 内容

InfoQ 2026-10-31 13:54 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=353fe017&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNhTYMmHebiaZEvaib1z9roeO8nfEibn89EJjoh4FPonuGeZTRdnTcF3N8QwM1zv8iaRoiaicEcwQRXhoR12NsXkyqyo216uAUEqvOp1k%2F0%3Fwx_fmt%3Djpeg)

GitLab DevSecOps 平台 19.4 版更新，为 GitLab Duo CLI 增添目标驱动模式、三款托管开源大模型、扩展 MCP 工具并细化 AI 成本控制。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 ｜ Matt Saunders

译者 ｜ 明知山

GitLab 发布 DevSecOps 平台 19.4 版本，为 GitLab Duo CLI 新增了目标驱动模式、三个托管开源权重模型、更多 Model Context Protocol (MCP) 工具，以及更精细的 AI 开销控制能力。此次发布让 GitLab 的智能体不再局限于单个提示词和预定义流程，同时智能体的操作仍受项目现有权限与审批规则约束。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3bfd85aa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNgWZaibIJa3ukyxpkiauH1mMNvKR7EboxicEKMw7C0ODkia7T6Hb706zn8o6ia0Fu5XMrCDyeoS1quJMibQLaHYrfjpJialfgJB1LPAsI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

GitLab Duo CLI 中新增的 /goal 命令 目前处于公开测试阶段，它接受一个开放式目标，并持续执行任务直到完成任务或达到迭代上限。一个模型负责实施变更，另一个模型对照既定目标检查进度。开发者可以停止运行、更改目标或重新引导智能体。任务在本地运行，并保留项目现有的上下文和控制机制。

> “此次发布将智能体自动化从单个开发者工具变成企业能够在已有控制体系下快速扩展的能力。”
>
> Manav Khurana，GitLab

GitLab 这里使用的“验证”一词有特定含义。第二个模型判断结果是否满足自然语言描述的目标，并非对代码进行形式化验证。该命令会报告无法解决的任务，迭代上限可避免任务无限执行。因此清晰的验收标准依然十分重要，尽管开发者无需监督每一个中间步骤。

GitLab Duo Agent Platform 还新增了对托管开源权重模型 Kimi K3、MiniMax M3 和 GLM 5.3 的支持。GitLab 表示，与许多同类前沿模型相比，这些模型的每 GitLab 积分最多可支持 4 倍的调用量。群组所有者可以为某项功能设置默认模型，并限制团队可选用的模型。企业可在常规工作中选用低成本模型，把成本更高的模型留给更适合它的任务。公告中未提供各模型的基准测试结果或每次调用的绝对价格，因此客户仍需针对自己的工作负载测试这些选项。

> “运行自动化的平台决定了智能体可以使用哪些工具，并统计消耗的资源。”
>
> Manav Khurana，GitLab

扩展后的 GitLab MCP 服务器工具 让第三方客户端中的智能体能够触发和检查流水线、打开和审查合并请求、更新工作项、浏览代码库以及管理漏洞。只读工具默认设置为“始终允许”，写入和删除操作默认设置为“始终询问”。管理员可以在群组或项目级别更改这些规则。大多数 MCP 工具在免费版、高级版和旗舰版可用，但漏洞管理工具仅旗舰版支持。

这是让编码智能体通过 MCP 执行操作而不授予无限制访问权限的更大规划的一部分。InfoQ 在 2025 年报道称，谷歌面向 Android Studio 的 Agent Mode 可以使用 MCP 访问外部工具。GitHub Copilot 也在其主要界面支持 MCP，并提供用于控制服务器访问权限的企业策略。GitLab 的方法是对每个工具单独设置权限策略，默认在修改操作前设置人工审核检查点。

当智能体自动运行而不是对单个提示词做出响应时，成本控制就变得更加重要。DevOps 咨询公司兼 GitLab 合作伙伴 ReleaseTEAM 警告称，“实际的风险在于自动化”，因为与每个流水线故障或新合并请求相关的流程每天可能运行数百次。该公司建议在将流程连接到高频触发器之前设置用量上限，再通过小规模试点监测资源消耗。

第四项主要更新是成本归属统计。现在的积分使用导出文件为每一条计费事件单独生成一行记录，包含用户、项目、会话、流程类型、积分数和 Token 数量。新的设置页面让所有者可以设置默认单用户用量上限，还能单独覆盖个别用户限额，无需调用 GraphQL API。开发者可以查看自己的消耗情况，当按需用量达到月度上限的 50% 或 80% 时，账单经理会收到预警。

本次更新是 GitLab 在 2026 年对 GitLab Duo 一系列迭代的延续。GitLab 19.2 让智能体处理依赖项修复和安全评审，但仍需人工审批变更。更早之前，18.10 和 18.11 版本引入了固定费率的自动化代码评审、Duo Agent Platform 的免费层级访问以及月度积分上限。19.4 版本将这些能力扩展到运行时间更长的开发任务，并让管理员更清晰地了解由此产生的成本。

GitLab 19.4 于 2026 年 9 月 17 日发布。/goal 命令面向 GitLab.com、GitLab 自托管版本和 GitLab Dedicated 的 Premium 和 Ultimate 客户，要求 GitLab 19.3 及以上版本搭配 Duo CLI 9.17.0 或更高版本。该命令与增强版 MCP 工具仍处于公开测试阶段，新的积分用量明细功能已正式可用。

查看英文原文：

<https://www.infoq.com/news/2026/10/gitlab-19-4-goal-driven-agents/>

声明：本文为 InfoQ 翻译，不代表平台观点，也不构成投资建议，未经许可禁止转载。

**END**

**转发，点赞，在看，安排一下？**![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=07743c14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FhLLZnAbUwNhPfdsLSlEjrQ4AWIhsrln2InLuwekX9d6o25MY7FJiay5cHOGeLxj2KE4PnNtzA5CojibEAkY73WfPywThWOU8Q5xjGsazuoRLc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D9)

今日好文推荐

[月烧 1.5 万亿 token，年烧 1.32 亿美元？Cursor 工程师的账单，凡人只能仰望](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296220&idx=1&sn=1dfd3288c7b4e38dffedc40526c4b8c0&scene=21#wechat_redirect)

[Anthropic团队零Rust经验起步，靠Claude完成核心API跨语言重构：CPU省40%，延迟降20%](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296157&idx=1&sn=c39c325949b7d1374796112db7d6caa2&scene=21#wechat_redirect)

[ChatGPT Pro 额度翻倍：是让步，不是福利？](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296202&idx=1&sn=6b625ea21224e0c6b486e65b797692d8&scene=21#wechat_redirect)

[Anthropic 取消编程面试：新人第一次有机会直接和资深工程师竞争](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296130&idx=1&sn=bfb0119da4c343a9dbc290fc2036f533&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ecae54c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=dc7de865&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651296315%26idx%3D3%26sn%3Dffa53f028f784343b6b1e6b81d7b48bc)
