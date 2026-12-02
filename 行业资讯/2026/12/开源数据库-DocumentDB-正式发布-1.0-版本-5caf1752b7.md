---
title: "开源数据库 DocumentDB 正式发布 1.0 版本"
source: "InfoQ 中文"
category: "行业资讯"
score: 70
published: "2026-12-02T20:05:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298437&idx=3&sn=d58115d915a310c982ad54d5f052ef0f"
tags: ["DocumentDB 1.0", "PostgreSQL", "MongoDB兼容"]
---

# 开源数据库 DocumentDB 正式发布 1.0 版本

基于PostgreSQL、MIT许可的开源文档数据库DocumentDB发布1.0版本，兼容MongoDB协议。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298437&idx=3&sn=d58115d915a310c982ad54d5f052ef0f)

## 内容

InfoQ 2026-12-02 20:05 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=382d9996&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNiaEcS9NLKsvP3EupgxaHQoFzibiaVD6IibbCvrmg8wPs7XDUpoD7sJ6x9iab36hafmQkaUxAyiaTFdu6lNY4F3k5KmQJMib4uQcdH5w0%2F0%3Fwx_fmt%3Djpeg)

DocumentDB 1.0 是首个正式发布的、基于 PostgreSQL 构建且采用 MIT 许可的开源文档数据库。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 ｜ Renato Losio

译者 ｜ 平川

DocumentDB 1.0 是首个正式发布的、基于 PostgreSQL 构建且采用 MIT 许可的开源文档数据库。它兼容 MongoDB 网络协议。大多数 MongoDB 驱动程序、工具和查询无需修改即可正常运行。

DocumentDB 包括一个提供 MongoDB API 兼容功能的 PostgreSQL 扩展，以及一个将 MongoDB 协议请求转换为 PostgreSQL 调用的网关组成。1.0 版本通过容器镜像支持 PostgreSQL 15–18 版本，并提供适用于 PostgreSQL 17 和 18 的 Linux 软件包，同时包含一个 Kubernetes 操作符。该正式版本的重点是安全性、稳定性，以及针对索引、聚合和地理空间查询的修复。

微软于 2025 年初宣布开源这个项目，旨在为开发者社区提供一个基于 PostgreSQL 的 NoSQL 数据存储，并全面公开了该引擎的架构和实现细节。几个月后，该项目加入了 Linux 基金会，并获得了包括亚马逊云科技、Cockroach Labs、谷歌、Snowflake 和 Yugabyte 在内的其他大型数据库组织的支持。在最近发表的“DocumentDB 与 MIT 许可： 构建、部署和分发前需知事项”一文中，开发团队阐述了 DocumentDB 宽松的 MIT 许可如何允许商业使用、修改和托管，而且无需披露专有代码，并将其与 MongoDB 的 SSPL 许可 进行了对比。

尽管该项目提供了一个专门讨论 DocumentDB 名称歧义 的页面，涵盖了开源项目、Azure DocumentDB 和 Azure Cosmos DB，但社区仍然对这一命名选择感到困惑。在 Hacker News 上一个热门的帖子中，用户 marifjeren 写道：

> 看在老天的份上，给它起个别的名字吧。DocumentDB 在大家口中已经是
>
> Amazon DocumentDB 了。

鉴于目前市场上已经有多种开源选项，微软产品经理 Patty Chow 解释了 为何开源文档数据库需要多种实现方案——在兼容 MongoDB 驱动程序和查询的同时，为开发人员提供更多部署和基础设施方面的选择。Chow 写道：

> MongoDB 为开发人员提供了一种广泛使用的文档数据处理方式。为人所熟悉的驱动程序和查询模式值得在替代实现中保留。这样，开发人员便能够在评估不同的存储和部署方案时继续运用那些知识。

在 Reddit 的一个讨论帖 中，一些从业者对当前与 MongoDB 的兼容性以及因名称相似所造成的产品混淆表示担忧。用户 716green 评论道：

> 与大家可能有的预期相比，MongoDB 与 FerretDB 之间的兼容性简直微乎其微。长期以来，我一直是 DocumentDB 的拥趸，而且我很欣赏微软对 FerretDB 的支持。

DocumentDB 提供了 PostgreSQL 扩展及其专有的兼容 MongoDB 的网关，而 FerretDB 则是一个独立的项目，它使用 DocumentDB 扩展作为后端，并提供自己的 MongoDB 兼容性接口。

最近，Layerbase 利用 YCSB 基准测试 对 FerretDB 和基于 PostgreSQL 的 DocumentDB 进行了初步对比，发现 DocumentDB 的读取吞吐量高出 20% 至 33%，而 FerretDB 在混合工作负载下的更新操作具有更低的尾部延迟。但同时他们也指出，这些结果尚不具有决定性。GitHub 上的一则开放问题 报告称，在多种工作负载下，DocumentDB 1.0 的查询延迟高于 MongoDB 9.0.4，但该结果尚未经过独立验证。

DocumentDB 的 发布说明 中包含升级路径和 已知问题。该项目计划设立单独的长期支持（LTS）和开发分支，其版本控制策略仍在讨论当中。

原文链接：

<https://www.infoq.com/news/2026/11/mongodb-compatible-documentdb/>

声明：本文为 InfoQ 翻译，未经许可禁止转载。

点击底部********阅读原文********访问 InfoQ 官网，获取更多精彩内容！****

**END**

**转发，点赞，在看，安排一下？**![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=07743c14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FhLLZnAbUwNhPfdsLSlEjrQ4AWIhsrln2InLuwekX9d6o25MY7FJiay5cHOGeLxj2KE4PnNtzA5CojibEAkY73WfPywThWOU8Q5xjGsazuoRLc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D9)

今日好文推荐

[影视飓风给大模型出了一道调色题，11 个顶尖模型集体翻车](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298340&idx=1&sn=3b30428cc9db25eafa33943a68261650&scene=21#wechat_redirect)

[快了 3 到 10 倍，但“Cursor”没了：马斯克把最受程序员欢迎的名字改成了 Grok Build](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298313&idx=1&sn=7a506258d7c8f5421ee32042f9471bd8&scene=21#wechat_redirect)

[“真希望谷歌把他们碾碎”：Anthropic、OpenAI的AI限速大戏，大家不买账](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298295&idx=1&sn=49ffc8046ec7efbec679e60e9adca62b&scene=21#wechat_redirect)

[封号靠大 V 捞人、涨价靠用户抓包，Google 把 AI 编程用户惹毛了](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298261&idx=1&sn=d5ad55452da6fc601d79bef74be5c309&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ecae54c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif)

[阅读原文](https://www.infoq.cn/article/k2Q7xBBucwOwxVoyq4LG)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=06c76306&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651298437%26idx%3D3%26sn%3Dd58115d915a310c982ad54d5f052ef0f)
