---
title: "Kubernetes 1.37 发布：稳定版 Metrics API 和 Beta 版 Rootless Kubele"
source: "InfoQ 中文"
category: "行业资讯"
score: 70
published: "2026-10-28T19:24:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296150&idx=3&sn=009fcb5563707c2ffd75c6a09c7b007d"
tags: ["Kubernetes 1.37", "Metrics API", "AI负载"]
---

# Kubernetes 1.37 发布：稳定版 Metrics API 和 Beta 版 Rootless Kubele

CNCF 发布 Kubernetes 1.37，Metrics API 转正、HPA 缩容至零转 Beta，并优化 AI/ML 工作负载。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296150&idx=3&sn=009fcb5563707c2ffd75c6a09c7b007d)

## 内容

InfoQ 2026-10-28 19:24 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4e18c696&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNjtJia5hpkHBCyVMlPKJvIs2Tq5KjRB6hOD3BI7fvB8RiaxiawLpcarWSibia97G8vHhsjtfBh20GKOFV1I0hpXNicS9elvK9woISTXU%2F0%3Fwx_fmt%3Djpeg)

云原生计算基金会（CNCF）宣布发布Kubernetes 1.37，该版本名为“Garhwal”，重点强调稳定性、安全性以及AI/ML工作负载优化。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 | Mostafa Radwan

译者 | 张卫滨

云原生计算基金会（CNCF）发布了 Kubernetes 1.37 版本，该版本命名为“Garhwal”，重点强调稳定性、安全性以及 AI/ML 工作负载优化。

1.37 版本的一个主要特性是 Metrics API 正式发布（general availability，GA）。metrics.k8s.io API 提供了一种监控和衡量节点与 Pod 健康状况的统一方式，从而支持 水平 Pod 自动扩缩容器（Horizontal Pod Autoscaler，HPA）、垂直 Pod 自动扩缩容器（Vertical Pod Autoscaler，VPA） 等自动扩缩容功能，以及 kubectl top 等命令。

本次发布中的 Alpha 特性包括工作负载感知调度。该 功能门控（feature gate） 名为`InPlacePodVerticalScalingSchedulerPreemption`，使调度器能够通过抢占低优先级工作负载，腾出已满载节点上的资源，从而让处于等待状态的高优先级应用进行原地（in-place）规格调整，使其能够得到调度执行。

1.37 版本中新增的 Pod 级 检查点（checkpoint）与恢复（restore） 特性，让 kubelet 能够创建检查点并从中恢复 Pod，使从业者更容易对运行中的容器的内存、进程树等进行快照，以便于进行调试或安全分析。

另一项进入 Alpha 阶段的功能是 StatefulSet 滚动更新的 Recreate 策略。这种针对 StatefulSet 的部署选项会删除所有的现有 Pod。该 功能标志 默认处于关闭状态，允许在更新过程中对卡住或处于等待状态的 Pod 进行干净恢复，而无需手动删除 Pod。

在 Kubernetes 1.37 中，HorizontalPodAutoscaler 的 缩容至零（scale-to-zero） 支持升级为 Beta 并默认启用。这有助于降低成本，尤其是在云环境中需要使用 GPU 的 AI/ML 工作负载的场景。

此外，用户命名空间（user namespace）或 Rootless 模式 下的 Kubelet 在本次发布中也升级为 Beta。`KubeletInUserNamespace`功能门控默认启用，允许 kubelet 等核心节点组件借助 Linux 用户命名空间，以非 root 身份在主机上运行，其目的在于降低容器逃逸攻击的影响。

韧性 watchcache 初始化（Resilient watchcache initialization） 在 1.37 版本中正式发布（GA）。在此之前，当 kube-apiserver 在大型集群中重启或失去缓存连接时，它会向 etcd 发起大量请求，造成性能问题并可能导致控制平面宕机。启用该默认的功能门控后，kube-apiserver 将安全地委派限定的请求，并以 HTTP 429 响应拒绝其余请求，从而优雅地提示请求过多。

CNCF 大使、Megazone Corp 技术布道师 Hoon Jo 在近期一篇 LinkedIn帖子 中强调了该特性的重要性。

> 韧性 watchcache 初始化已经稳定并锁定开启，使 kube-apiserver 不会在启动时向 etcd 发起洪峰请求。

此外，Pod 证书（pod certificates） 在 1.37 版本中升级为稳定版本（stable）。这为 Pod 之间的安全通信提供了原生支持，无需依赖外部工具即可在内部服务之间引导建立 mTLS。

Kubernetes 1.37 版本共包含 67 项增强，其中 27 项 Alpha 特性、23 项升级为 Beta、16 项正式发布或已稳定、1 项弃用或移除。

有关 Kubernetes 1.37 发布的更多信息，用户可参阅官方发布说明与 发布说明 和 文档，获取增强、弃用与移除项的完整列表。

下一个版本 1.38 预计将于 2026 年 12 月发布。

查看英文原文：

Kubernetes 1.37 Released: Stable Metrics API and Rootless Kubelet in Beta (<https://www.infoq.com/news/2026/09/kubernetes-1-37/)>

**END**

**转发，点赞，在看，安排一下？**![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=07743c14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FhLLZnAbUwNhPfdsLSlEjrQ4AWIhsrln2InLuwekX9d6o25MY7FJiay5cHOGeLxj2KE4PnNtzA5CojibEAkY73WfPywThWOU8Q5xjGsazuoRLc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D9)

今日好文推荐

[Claude Code 撑起史上最大 IPO，被封号不退费的中国开发者撑起那 5%“脏收入”](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296067&idx=1&sn=c6f6f20c4cd5e3c829c672de5a61d3ba&scene=21#wechat_redirect)

[微软向 6 万员工发出自愿离职邀请：覆盖全球超四分之一员工，副总裁也在列](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296053&idx=1&sn=68abf8751578c28117353d61618af9cf&scene=21#wechat_redirect)

[刚刚，GPT-6.1 Terra 发布：编程性能逼近 Opus 5.5，成本不到其 1/5](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296040&idx=1&sn=91522a8976ad98f07c4a491753086d35&scene=21#wechat_redirect)

[突发｜Anthropic 内部系统被 AI Agent 12 小时攻破！会议记录、员工薪酬、内部模型讨论遭访问](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295995&idx=1&sn=9a85e5be15f0412ab590fe0d3f2e33c9&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=9ddee483&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D14)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=4911a1cd&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651296150%26idx%3D3%26sn%3D009fcb5563707c2ffd75c6a09c7b007d)
