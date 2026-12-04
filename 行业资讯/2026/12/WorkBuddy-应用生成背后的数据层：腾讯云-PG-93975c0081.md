---
title: "WorkBuddy 应用生成背后的数据层：腾讯云 PG"
source: "InfoQ 中文"
category: "行业资讯"
score: 68
published: "2026-12-04T16:46:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298622&idx=3&sn=4b36165dc35825592897497845f425bd"
tags: ["WorkBuddy", "腾讯云PG", "Agent数据库"]
---

# WorkBuddy 应用生成背后的数据层：腾讯云 PG

腾讯 WorkBuddy 上线一句话生成全栈应用能力，每个应用的数据库由腾讯云 PostgreSQL 自动供给与签发凭据。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298622&idx=3&sn=4b36165dc35825592897497845f425bd)

## 内容

InfoQ 2026-12-04 16:46 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b258443d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNjZ3Yx6uJHuIkOhWJiapRIIRU31pgv0iasPZEjxREcCYykMwGMZWGY4L6rtPcLp8WSqsLZLt66MkFWuicmHicsCYmxSFiaRFPs0IjDs%2F0%3Fwx_fmt%3Djpeg)

让 AI 负责 Coding，让 腾讯云 Supabase (云开发 CloudBase for Supabase 版) 负责后端，让 腾讯云 PostgreSQL 负责数据。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

1 数据库的新用户，是 Agent

9 月 17 日，腾讯 WorkBuddy 发布 5.5.6 版本，上线全栈「应用」生成能力：用户用一句话描述需求，就能生成一个带云数据库、文件存储、注册登录的完整网页应用，免部署，发布即得访问链接。

每一个开启云服务的 WorkBuddy 应用，它的表、它的行、它的用户权限、它未来可能长出来的向量索引，都跑在腾讯云数据库 PostgreSQL 上。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=dfc8e947&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FDkmqcxOVbCm9FbPf48xLdib3c6bREDcAALto8rYKdwB4FCqmDibD6eJK6WjuXDOuH2QicTb5B2cBQHdBOXrJXvuloJJPg8gJ6GBcev2DnOTvNs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D3)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=c3e849cd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FDkmqcxOVbClicMmJhJ5ZfBaVbZiaVUqoLWl8XUCt2eIdqgf2tDkYSubiaZIShibd9ic57PI9AD4NWGsK5KW9RTW2H7vMplVsoRFAOib9Wh1z2f7aY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D4)

2 一句话的背后：一次无人参与的数据库供给

对 WorkBuddy 的用户来说，整个过程被压缩成了一个动作：确认开启云服务，应用就“有了后端”。

但对数据库来说，这个动作在几秒内触发了一整条链路：

1. 从资源池中分配一个独立的环境，完成初始化；
2. 拉起对应的数据访问服务，签发一组只属于这个环境的访问凭据；
3. 建表、建索引、定义行级安全策略（RLS），并把权限声明固化为 SQL；
4. 对外发布一个可访问的 HTTPS 数据接口，应用立刻可读写。

没有人工开通，数据库拥有了一个不看控制台的用户——Agent。

这不是偶然现象，而是一个正在发生的产业拐点。IDC 预测，全球活跃 Agent 的数量到 2030 年，五年增长近 80 倍，年复合增长率 139%；这些 Agent 每年执行的任务数，将从 440 亿次增长到 415 万亿次（年复合增长率 524%）。Gartner 则预测，到 2028 年，80% 的生成式 AI 商业应用将直接构建在现有的数据管理平台之上。因此未来新增的应用，绝大部分将由 Agent 生产；而这些应用的数据层，绝大部分会长在已有的数据库上。于是数据库要服务的对象变了——不再是"几十个由工程师精心设计、长期维护、有明确容量规划的应用"，而是"海量、由 Agent 在几秒内生成、绝大多数长期低频、却随时可能突然爆量的应用"。海量的数据库、完全不可预测的负载、全程没有 DBA——这不是"把原来的数据库卖得更便宜"能解决的问题，而是数据库这一层必须重新设计。

3 腾讯云数据库 PostgreSQL，不只是“存数据”

腾讯云数据库 PostgreSQL 并非只是存表。WorkBuddy 生成的应用里，有相当一部分是 AI 应用——它们需要语义搜索、需要知识库、需要记住上下文。

这些能力我们没有让用户去拼接一套新的中间件，而是长在同一个 PostgreSQL 实例里：

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=61903384&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FDkmqcxOVbCljRwZk9CysiajLTTKtNIdjMrd2IdNRswiaHbvrJWXepLfiaiaCmhpOryzvdBjeUTTxw1oWNjtk0JpzUvMb2XYSdbA4mdnZR5icjibpM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D9)

一个 AI 应用不需要额外的向量数据库、图数据库和记忆存储。 业务数据、向量、图谱、记忆共享同一个实例、同一套 RLS 权限、同一份备份与监控。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=b6f9af7a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FDkmqcxOVbCk1icwIVZlzfCmf56fKSOxzcFUwTAH3rxcJgmMcNKsaAsMutl9brkTFvyjakXc1Uj7SEEWnNnJzklEkkabpGVXCLW0EUUAs4Zkw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D10)

4

腾讯云 Cloudbase for Supabase 版：同一个 PostgreSQL 的第二种打开方式

如果 WorkBuddy 代表的是“用户完全不感知数据库”的极致形态，那么腾讯云 Supabase (云开发 CloudBase for Supabase 版) 代表的是另一端：开发者要一套完整的、开源的、可迁移的后端。

它建立在同一个 PostgreSQL 之上，把开发者通常需要自己搭建的那一层补齐：

* REST 服务：建表即 REST API，前端直连，零后端代码；
* Auth：邮箱 / 手机 / 社交登录、MFA、SSO，登录即产生标准 JWT，直接驱动 RLS；
* Realtime：基于数据库变更的实时订阅推送；
* Storage：文件存储与 CDN，权限同样由 RLS 控制；
* Edge Functions：靠近用户的边缘计算；
* Studio：可视化的表编辑、SQL 与日志管理。

5 如果你在做 Vibe Coding 平台，数据库这一层可以交给我们

除 WorkBuddy 外，当 AI 生成应用的速度和规模超出人力运维的边界，后端基础设施本身就必须先为 Agent 而设计——这是所有 Vibe Coding 平台正在遇到的同一道题。如果你正在构建 Vibe Coding 产品、企业内部的 AI 开发平台，或任何需要"为每个应用提供一个后端"的产品，数据库这一层我们可以提供：

* 多租户资源隔离：通过 API 批量创建和管理数据库环境，一应用一环境，资源与数据天然隔离，任一应用的异常流量不影响其他应用；
* 基于凭据的权限收敛：每个环境签发独立凭据，Agent 直连环境自行完成建库建表，无需平台后端中转，权限边界由基础设施保证；
* 弹性升降配：随时独立升降配、升配立即生效，超出额度自动转按量，业务不中断。

Agent 会写出越来越多的应用，这些应用会长出越来越多的表、越来越多的向量、越来越多的记忆。它们需要一个能在秒级内被创建、在无人值守时被隔离、在爆量时被单独升配、在不需要时被回收的数据库。这件事我们已经做了很久。现在，它开始跑在那些由 Agent 批量生成的真实应用背后。让 AI 负责 Coding，让 腾讯云 Supabase (云开发 CloudBase for Supabase 版) 负责后端，让 腾讯云 PostgreSQL 负责数据。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=7a8d7fab&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNgKt2cjS1J3FIWjGdSpZouLibFnHNpFROvyudibDCCE5QNiaeEzbzcuCs82uAhG4cKMQW3kZSNGbbOkfYWPsK5nFe6aLUobicEIlI0%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D3)活动推荐

12 月 12 日，腾讯云 DBTalk 数据库 AI 技术沙龙 · 上海站即将开启！

本期围绕腾讯云 Supabase、PostgreSQL 和 Cloudbase for Supabase 三大技术实践，深入探讨 NoCode 应用的生产级后端建设、多 Agent 协作中的记忆共享与沙箱隔离，以及一体化 BaaS 在 AI 应用开发中的落地经验。更有 Workshop 现场实操，带上电脑一起解锁 AI 应用开发新技能！

立即扫码免费报名吧~

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=868e0bb4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FhLLZnAbUwNgSYicwbvk9hDoxeLBrbt4oYfaXJRrMicx5B638Pu8zGLCfJ6mmWMzcOh6gazO4hkkOgndDMrMI5X9BYSxzHA23zaZsAtnCLticSE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**END**

**转发，点赞，在看，安排一下？**![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=07743c14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FhLLZnAbUwNhPfdsLSlEjrQ4AWIhsrln2InLuwekX9d6o25MY7FJiay5cHOGeLxj2KE4PnNtzA5CojibEAkY73WfPywThWOU8Q5xjGsazuoRLc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D9)

今日好文推荐

[DeepSeek 开源昇腾生产级推理代码：三步走通国产算力闭环，正逢英伟达收紧全球合规准入](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298357&idx=1&sn=c5a9ccc829577b09a93f2188bd68a557&scene=21#wechat_redirect)

[影视飓风给大模型出了一道调色题，11 个顶尖模型集体翻车](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298340&idx=1&sn=3b30428cc9db25eafa33943a68261650&scene=21#wechat_redirect)

[快了 3 到 10 倍，但“Cursor”没了：马斯克把最受程序员欢迎的名字改成了 Grok Build](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298313&idx=1&sn=7a506258d7c8f5421ee32042f9471bd8&scene=21#wechat_redirect)

[“真希望谷歌把他们碾碎”：Anthropic、OpenAI的AI限速大戏，大家不买账](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298295&idx=1&sn=49ffc8046ec7efbec679e60e9adca62b&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ecae54c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=001b1642&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651298622%26idx%3D3%26sn%3D4b36165dc35825592897497845f425bd)
