---
title: "Cursor 使用基于 S3 的 WAL，将 Git 存储扩展到每秒 300 多次 Push"
source: "InfoQ 中文"
category: "行业资讯"
score: 74
published: "2026-10-17T14:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295294&idx=4&sn=5e82691ef9b336e27300d48039eaee07"
tags: ["Cursor Continuity", "S3 WAL", "Git存储"]
---

# Cursor 使用基于 S3 的 WAL，将 Git 存储扩展到每秒 300 多次 Push

Cursor发布Continuity架构，以S3预写日志为一致性来源，合成测试中每秒处理超300次Push。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295294&idx=4&sn=5e82691ef9b336e27300d48039eaee07)

## 内容

InfoQ 2026-10-17 14:00 河北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=97030a4e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNia8gjNQiarjqbcfBOS0UpAreWcUJHRwGSxzFzZlF6rOLGibicQbnOT6ictQ5vuYeK8FeXx2Jnfez4FmcWJZnaOs3ibpJAQ1tHwjhrHw%2F0%3Fwx_fmt%3Djpeg)

Cursor 开发的 Git 存储架构 Continuity，可以用 S3 上的预写日志（Write-Ahead Log，WAL）作为数据的最终依据，而不再依靠副本之间的协调来保证一致性。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 ｜ Leela Kumili

  译者 ｜ 马可薇

Cursor 开发的 Git 存储架构 Continuity，可以用 S3 上的预写日志（Write-Ahead Log，WAL）作为数据的最终依据，而不再依靠副本之间的协调来保证一致性。在合成测试中，Cursor 在最多使用 100 个副本时，读取能力能够随副本数量线性增长；使用 S3 Express One Zone 时，每秒处理的 Push 请求超过 300 次。这套架构既能应对 CI 负载繁重的大型代码仓库，也能支持 Coding Agent 创建的大量小型仓库。

要支撑大规模 Git 托管，离不开本地 Git 仓库和 packfile（打包文件）。GitHub 的 Spokes 架构 通过维护多个 NVMe 副本来提供存储能力，并使用 三阶段提交 更新 Git 引用。各副本由此保持同步，读取请求也可以交给任意一个副本处理。不过，副本越多，协调操作带来的开销就越大。

Continuity 采用了不同的思路：将 S3 上的 WAL 作为持久化存储的事实来源。Cursor 会把 Push 上传的数据写入 S3，并将相应的引用更新记录到 WAL 中。只有所需数据完成持久化后，系统才会确认 Push 成功，确保请求得到确认时，数据已经可靠存储。此外，Cursor 还会对操作进行批处理，降低 S3 PUT 请求的延迟对吞吐量的影响。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b3288685&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNjFnv6UrFSQPUvcVe9FCOGrriccAveibyCje0loDguRCLaMfNRic4MY3JlzEfwvO8SKUiasaHpsSNicZyDHMffBAQSxkBlpZEcU8hxQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Continuity 架构（来源：Cursor 博客）

Cursor 工程师 Vicent Martí 表示，本地 NVMe 上的 Git 仓库只是温缓存，并非权威副本。系统通过 Rendezvous Hashing（会合哈希）选择优先处理请求的节点，同时利用 S3 上的原子比较并交换（Compare-and-Swap）操作，让任意服务器都能接受 Push 请求。如果本地没有相应的仓库副本，系统也可以根据 WAL 重新生成仓库。

WAL 更新通过 UDP Gossip 协议在节点间传播，系统则通过带条件的 S3 读取来校验副本状态。Cursor 称，这类读取的平均耗时不到 10 毫秒。即使 Gossip 消息丢失，也不会影响数据正确性，因为 S3 始终是事实来源。

这种存储设计也引发了与数据库架构的比较。高级软件工程师 Maksim Al Dandan 在 相关讨论 中指出，Continuity 相当于把 Git 存储当作数据库来设计。在这一思路下，Push 的一致性保证、Force Push 涉及的事务，以及时间点恢复（Point-in-Time Recovery）等问题，都值得进一步关注。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3461f048&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNjlIv4iaLSWhBR1jNBzE8VCfJ3IhzYEXzeOe7jl7UCibMMeq25N7Ur4y7Frib1D0t7nhqiaIyLb1DcrJS1nPhNxkhlpqhPjyVqvImY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Continuity 的 Push 流程（来源：Cursor 博客）

Casey Lee 是 Liatrio 的 CTO，曾在 AWS 工作。他在 相关评论 中强调了这一架构转变：S3 中的 WAL 才是事实来源，本地 NVMe 只负责缓存。Lee 同时指出，Cursor 公布的性能数据尚未经过独立验证。

Continuity 也改变了副本扩展和 Git 压缩的处理方式。Cursor 表示，单体仓库（monorepo）可以为 CI 工作负载扩展到数百个副本；对于暂时没有活动的仓库，则可以等到需要时再生成本地副本。Git 压缩只由主副本执行，其他副本直接从 S3 下载压缩后生成的 packfile。这样做减少了重复的 CPU 开销，但会增加带宽消耗。

在使用 Cursor 自己的 everysphere 单体仓库进行的合成测试中，使用 S3 Standard 时，系统每秒最多可处理 120 次 Push；换用 S3 Express One Zone 后，每秒处理量超过 300 次。当吞吐量进一步提高时，Git 压缩成为新的性能瓶颈。Cursor 表示，测试中的 Push 操作满足线性一致性要求，且数据在请求得到确认前就已持久化到外部存储；Clone 操作也始终保持一致性。

Continuity 将一致性保障的核心从副本层转移到了持久化对象存储。它不再要求多个副本通过同步协调来维持一致状态，而是让各个本地仓库独立地向 S3 中记录的状态收敛。相应地，系统需要依靠存储校验和异步传播来保证副本状态，并付出额外的带宽成本，以减少副本之间的协调开销。

查看英文原文：

Cursor Uses S3 WAL to Scale Git Storage to More than 300 Pushes per Second(<https://www.infoq.com/news/2026/09/cursor-continuity-git-storage/)>

声明：本文为 InfoQ 翻译，未经许可禁止转载。

点击底部********阅读原文********访问 InfoQ 官网，获取更多精彩内容！****

今日好文推荐

[17岁 Kimi 架构核心参与者离职，确认将赴湾区，下一站引发猜想](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295244&idx=1&sn=0904c578c7456726be51138e945b3922&scene=21#wechat_redirect)

[Meta 新模型杀回AI第一梯队，Alexandr Wang 亲述 Muse 7个月翻身内幕](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651294890&idx=1&sn=848d1b525d42640af8cf55e79a65d4b1&scene=21#wechat_redirect)

[软件完蛋了吗？REA三天狂揽12万星：无需源码，Agent就能克隆一切软件](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651294836&idx=1&sn=b9c9523d4298f69b3eb4ea743c2329ae&scene=21#wechat_redirect)

[DeepSeek被曝新融资至少800亿；微软发布类Jev决策模型，速度约GPT-6 Sol 35倍；Node.js之父加入Cloudflare，Deno一年后停止开发｜Q资讯](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651294780&idx=1&sn=22f666e51650d071d09c0df32d7bf7b3&scene=21#wechat_redirect)

**![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=96dcd2ce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D3)**

[阅读原文](https://www.infoq.cn/article/QPf1GXbpDxhcCHHP4xfo)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=c3412cac&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651295294%26idx%3D4%26sn%3D5e82691ef9b336e27300d48039eaee07)
