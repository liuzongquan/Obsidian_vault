---
title: "一块 GPU 空转 11 天？Adobe 用 Prometheus 找出问题所在"
source: "InfoQ 中文"
category: "行业资讯"
score: 64
published: "2026-10-25T10:15:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295930&idx=4&sn=f743e5f990a24fd3140fa1d6cbbebcb5"
tags: ["Prometheus", "GPU利用率", "多租户"]
---

# 一块 GPU 空转 11 天？Adobe 用 Prometheus 找出问题所在

Adobe介绍开源多租户Prometheus代理方案，让团队安全自助查看GPU利用率等自有指标。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295930&idx=4&sn=f743e5f990a24fd3140fa1d6cbbebcb5)

## 内容

InfoQ 2026-10-25 10:15 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=78726ef9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNiaNwicQRcbN5XwsctgBnQK8icAWHjKx3fx2KKJicnamXibLoibez1EGjLVqqKxhGibReHRHDRtF5gBDibxflawdYNhzxpa2hcfFrPWt8k%2F0%3Fwx_fmt%3Djpeg)

Kubernetes 团队有了更安全的方式查看自己的 GPU 指标。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 ｜ Craig Risi

译者 ｜ 田橙

Adobe 工程师 介绍了 一种开源方案，让团队能够在多租户 Kubernetes 环境中自助访问自己的 Prometheus 指标，同时不会暴露其他团队共享的指标数据。该设计尤其针对大量使用 GPU 的环境，因为团队可能需要查看 GPU 利用率和功耗，以了解昂贵的加速器资源是否得到了实际利用。

这个问题很直观，却很难安全地解决。一个中心化 Prometheus 实例可能包含来自数千个命名空间的指标，因此不适合向租户开放不受限制的访问权限。允许每个团队执行查询可能会暴露其他团队的数据，而让大量用户查询共享存储，也可能导致性能问题和“吵闹邻居”问题。Adobe 的解决方案是在用户与中心 Prometheus 之间放置一个能够识别租户的代理，并可选择为每个租户提供一个规模较小的独立 Prometheus 实例。

该架构采用现有的 Kubernetes 和 CNCF 技术，而不是引入另一个指标平台。请求首先经过 NGINX 和 kube-rbac-proxy 完成身份验证和授权，然后再到达多租户 Prometheus 代理。代理会识别租户、发现可用的 Prometheus 后端，并将查询范围限制在该租户的命名空间内。

其中一个关键组件是 prom-label-proxy，它会修改传入的 PromQL 查询，强制添加命名空间约束。这一点非常重要，因为仅仅要求开发者在查询中包含正确的命名空间，并不能形成足够可靠的安全边界。代理会在查询到达 Prometheus 之前应用这一限制，从而防止租户故意构造能够访问其他命名空间的查询。

该平台还引入了一个名为 MetricAccess 的 Kubernetes 自定义资源，允许团队声明自己需要哪些指标。指标定义可以使用准确的指标名称、正则表达式或 PromQL 选择器。这既提供了一种自助机制，又将底层的数据采集和访问控制保留在平台团队手中。

对于需要自有仪表板和告警的团队，该设计可以定期通过 remote write 将经过筛选的一组指标写入租户专属的 Prometheus 实例。启用 metricIsolation 后，只会采集该租户自己的时间序列，既减少租户 Prometheus 中存储的数据量，也限制了可供查询的数据范围。

Adobe 表示，在一个示例配置中，某个租户存储的时间序列数量从超过 10,000 条减少到了约 300 条。除了降低存储和查询需求外，这还形成了另一道隔离边界：从未被采集到租户存储中的数据，之后也就不可能通过该存储暴露出去。

这种分离方式也改变了运维模式。中心 Prometheus 继续负责整个基础设施范围内的数据采集，而租户专属的 Prometheus 实例则负责各个团队所需的仪表板和查询。因此，共享系统不必再为每位开发者的日常可观测性查询提供服务。

眼下最直接的使用场景是 GPU 可见性。加速器资源可能是一项巨大的基础设施成本，但分配了 GPU，并不意味着这些 GPU 正在执行有价值的工作。作者提到，他们曾发现一块 GPU 尽管已经分配并处于通电状态，利用率却连续 11 天保持为零。

借助 GPU 利用率、帧缓冲区内存、功耗和请求速率等指标，团队可以构建查询，识别闲置 GPU、消耗电力却没有对应应用流量的 GPU，或者虽然工作负载正在接收流量、GPU 资源却仍未得到充分利用的情况。

尽管 GPU 是最直观的示例，但该架构并非 GPU 专用。其底层模式是一套面向租户的可观测性层，围绕身份验证、查询隔离、受控的指标访问以及可选的租户专属存储构建。

随着 Kubernetes 集群逐渐成为应用团队、数据工作负载和 AI 工作负载共享的平台，这一点变得越来越重要。平台团队既需要为开发者提供足够的可观测性，又不能让中心遥测系统变成安全风险或性能瓶颈。

针对同一类多租户问题，目前已有多种成熟方案。例如，Grafana Mimir 在架构中内置了多租户隔离能力，使用租户标识符限定指标查询范围，并要求通过身份验证层建立正确的租户上下文。Mimir 还提供查询前端能力，用于管理和扩展读取路径。Cortex 是多个 Prometheus 兼容托管服务所基于的项目，它采用类似的 X-Scope-OrgID 模型，在租户之间隔离指标数据。Adobe 的方案略有不同：它保留共享 Prometheus 环境，同时在外围增加 Kubernetes 感知的访问控制和基于命名空间的过滤机制。

原文链接：

<https://www.infoq.com/news/2026/09/kubernetes-gpu-metrics/>

声明：本文为 InfoQ 翻译，未经许可禁止转载。

**END**

**转发，点赞，在看，安排一下？**![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=07743c14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FhLLZnAbUwNhPfdsLSlEjrQ4AWIhsrln2InLuwekX9d6o25MY7FJiay5cHOGeLxj2KE4PnNtzA5CojibEAkY73WfPywThWOU8Q5xjGsazuoRLc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D9)

今日好文推荐

[Kimi K3.1 Pro刚发布，社区先炸了：比K3快、性能逼近Opus，但额度10分钟就烧光了](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295910&idx=1&sn=69fe74ceaa7e133f8c64496e3989a96c&scene=21#wechat_redirect)

[谷歌宁愿少卖云算力，也要先把算力留给 Gemini：皮查伊罕见长访谈，披露 AI 自我改进与算力争夺内幕](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295915&idx=1&sn=3a6a87445fd57e85bc1ee4b859b38efb&scene=21#wechat_redirect)

[全网恐慌48小时，拯救互联网的却是一个“无名之辈”](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295855&idx=1&sn=16730077bc404a0731c8bca9bad50a41&scene=21#wechat_redirect)

[全球 70% 网站一夜告急，日本首相催打补丁！详解PHP暴雷事件始末](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295776&idx=1&sn=4abf71ba22e010b5b0eff50003540717&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=96dcd2ce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D3)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=3a0c9e54&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651295930%26idx%3D4%26sn%3Df743e5f990a24fd3140fa1d6cbbebcb5)
