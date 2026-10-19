---
title: "Cloudflare 修复了容器中的跨租户数据泄露问题"
source: "InfoQ 中文"
category: "技术工程"
score: 74
published: "2026-10-19T14:24:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295407&idx=4&sn=99d7b1b770fe9bc89cf7ca7a6b6bc3ae"
tags: ["Cloudflare", "容器隔离", "跨租户泄露"]
---

# Cloudflare 修复了容器中的跨租户数据泄露问题

Cloudflare披露并修复Containers平台跨租户数据泄露漏洞，源于dm-thin块未清零。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295407&idx=4&sn=99d7b1b770fe9bc89cf7ca7a6b6bc3ae)

## 内容

InfoQ 2026-10-19 14:24 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=68e69f71&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNjdf76wkpRhhERZSHmZL05xaatdEBkQvKT8Z5a2NjgXs0ricFqRvh54R2FmDDEVDhQS8Swoy3nW0t29ibqiaT85t3WMuHARAv29F4%2F0%3Fwx_fmt%3Djpeg)

Cloudflare 最近披露了其 Containers 平台中存在的一个跨租户数据泄露漏洞。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 | Steef-Jan Wiggers

译者 | 平川

Cloudflare 最近披露了其 Containers 平台中存在的一个 跨租户数据泄露漏洞。该平台也为 Cloudflare Sandboxes 提供支持。Workers 付费账户的客户可以恢复同一主机上其他客户容器遗留的磁盘块。Cloudflare 已经修复了这个漏洞，并表示未发现任何该漏洞被恶意利用的证据。该漏洞并非出在虚拟机边界上，而是源于其底层的存储分配器。

Accomplish 公司安全研究员 Oren Yomtov 于 9 月 4 日通过 Cloudflare 的漏洞赏金计划报告了该问题。

每个 Cloudflare 容器都在一个 Firecracker 虚拟机中运行。该虚拟机具有可写入的根磁盘，并通过 Linux 设备映射器（device mapper）的精简配置机制进行配置。受影响的资源池使用了 64 KiB 的精简块大小，并且配置了 skip\_block\_zeroing 选项。该选项会指示 dm-thin 在对外暴露新分配的块之前不对其执行清空操作。

正是这种组合导致了安全漏洞。向未映射区域写入单个 4 KiB 块时，会导致 dm-thin 从跨客户账户共享的资源池中分配一个 64 KiB 的物理块。该写入操作仅覆盖了自身占用的 4KiB 空间，剩余多达 60 KiB 的空间仍然可能保留着之前容器写入的内容。因此，对磁盘进行原始读取时，就可能会返回新容器从未写入过的字节。

研究人员利用 ext4 目录块校验和，将自己写入的块与其他所有人的块区分开来。在六个生产环境部署中，所有 5614 个可测试的目录块均来自其他用户，共识别出 2700 个不同的外部目录索引节点。在横跨四大洲的 24 个部署点以及 22 个底层节点中，分别有 18 个和 20 个发现了残留数据。成功恢复的块类型包括目录结构、数据库页以及结构完整的 SQLite 数据库。

Cloudflare 对这些限制做了明确说明：攻击者无法选择受害者、工作负载或主机，无法读取正在连接的磁盘，也无法保证残留数据是否存在。数据暴露取决于 Cloudflare 将工作负载部署到了什么位置，以及 dm-thin 恰好重新分配了哪些已释放的块。研究人员并未演示如何篡改其他客户的数据，也未展示任何对可用性的影响。

在 LinkedIn 上，安全从业者的讨论重点并不是平台本身，而是隔离机制在何处出现了故障。Visa 高级云安全工程师 Peter Ward 指出，这种情况会反复出现：

> 这是存储层的租户隔离机制失效，而非应用程序 Bug。

他认为，对于临时磁盘和共享主机，控制平面应明确实施“分配时清零”或“释放时擦除”检查，而不能仅依赖网络隔离；他还提供了一个测试方法，团队可以将其应用于任何容器或无服务器平台：检查每个被重复使用的卷路径是否在分配时进行了清零，并将共享存储上的残留数据视为首要的隔离控制项。

从事云计算和网络安全领域工作的技术专家 Sherin Shahanas 指出，根本原因很少得到验证：

> “隔离”通常只是架构层面的说法，而不是在存储层做过单独测试的内容。

对于运行任何共享基础设施类型（无论是容器、虚拟机还是共享虚拟化集群）的团队，他提了一个问题：他们是否知道，还是仅仅假设，已经释放的块在被重新使用前已经清零了。

这个问题提得恰逢其时。该漏洞披露恰好发生在两款产品发布之间：微软正式发布 Azure Container Apps Sandboxes，称每个工作负载都在硬件隔离的微虚拟机（microVM）边界内运行；谷歌则发布了 GKE Pod 快照 的基准测试结果——该功能可以利用 gVisor 对内存和磁盘进行检查点备份，并将结果存储在 Cloud Storage 中。这两家供应商都在为执行不可信代码的智能代理工作负载提供隔离方案。Cloudflare 的漏洞披露提醒我们，保障范围不只涉及公告中提到的层级，还包括那些层级之下的所有层级，包括块分配器。

如果这些反应具有代表性，那么从业者从中得出的教训在于关注验证环节，而不单是供应商选择。Firecracker 的边界经受住了考验。数据泄露问题出在边界之下。具体来说，是某个性能优化选项跳过了块复用时的清零操作。

Cloudflare 的响应非常迅速，但时间线显示，仅靠修复是不够的。该报告是 9 月 4 日 15:26（UTC）收到的。Cloudflare 于 18:45 创建了事件工单，21:27 合并了运行时修复程序，22:03 合并了针对新资源池和在线资源池的更改，并于当天 23:15 开始分批部署。部署于 9 月 7 日全部完成。

移除 skip\_block\_zeroing 恢复了新分配块的默认行为，但并未清理已映射到现有精简块设备中的块——无论这些块位于正在运行的容器磁盘中，还是位于各主机为 OCI 镜像层准备的快照缓存中。新容器可能会继承这些映射关系，而不是重新分配这些块。因此，Cloudflare 停用了所有正在运行的容器磁盘，在非高峰时段清空了主机数据，重启了虚拟机，并清空了每台主机的镜像缓存。该清理工作已于 9 月 19 日完成。

Cloudflare 表示，在发现该问题后，他们根据“先进行小规模写入，后进行大规模读取”这一特征模式构建了检测签名，并将其应用于留存的历史磁盘 I/O 遥测数据。分析结果显示，仅有研究人员以及他们自己的工程师在进行授权验证时产生的活动符合该模式。

研究人员证实，变更生效后，他们的概念验证已经无法正常运行。而且，在研究人员提交漏洞报告后，在他们控制下恢复的数据已经被安全地删除。Cloudflare 于 9 月 14 日发放了赏金。

原文链接：

<https://www.infoq.com/news/2026/10/cloudflare-cross-tenant-exposure/>

今日好文推荐

[AI生成的代码看不懂就扔掉重来：一位首席架构师的 5 条 Agent 编程反常识原则](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295352&idx=1&sn=9ee14521ea3fad2bf13007ac2abec56f&scene=21#wechat_redirect)

[干掉 Bun 和 Tauri，旧插件全部报废！OpenCode 2.0 正式发布：一次“重大改造”](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295294&idx=1&sn=7ee15d8d6e2119e53b35255c35cf995c&scene=21#wechat_redirect)

[Meta 发布 Muse Spark Open，号称全美最强开源模型，但编程基测输给智谱、Kimi](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295222&idx=1&sn=4950ae783dc7ee419863243bb090b878&scene=21#wechat_redirect)

[同年生的AI明星公司：一个要造出 4257 个百万富翁，一个有了2亿用户也没活下来](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295081&idx=1&sn=03a246595cfc56c6bd9d342f18a89bba&scene=21#wechat_redirect)

**![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=96dcd2ce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D3)**

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=120b89b8&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651295407%26idx%3D4%26sn%3D99d7b1b770fe9bc89cf7ca7a6b6bc3ae)
