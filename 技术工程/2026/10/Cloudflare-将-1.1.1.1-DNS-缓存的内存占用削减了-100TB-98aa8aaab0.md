---
title: "Cloudflare 将 1.1.1.1 DNS 缓存的内存占用削减了 100TB"
source: "InfoQ 中文"
category: "技术工程"
score: 68
published: "2026-10-13T19:40:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651294925&idx=4&sn=7c6c497f9f71a446b6793072d2fe51e4"
tags: ["Cloudflare", "DNS缓存", "内存优化"]
---

# Cloudflare 将 1.1.1.1 DNS 缓存的内存占用削减了 100TB

Cloudflare重构1.1.1.1 DNS缓存内存表示，单条目占用降56%，集群释放约100TB内存。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651294925&idx=4&sn=7c6c497f9f71a446b6793072d2fe51e4)

## 内容

InfoQ 2026-10-13 19:40 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=25892362&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNjG80fbWmQfcgicqKnx5CZnTcJuD0ozib251ia1HowoBzHCd16ibZFmFK5g1kzq1P2tjoOJiaIhyXV36V8pIUlSbZIuiaHJcZDELozwE%2F0%3Fwx_fmt%3Djpeg)

Cloudflare 重新设计了其 1.1.1.1 解析器所使用的 DNS 缓存的内存表示，将每个条目的基准占用空间减少了 56%，并在整个服务器集群中释放了约 100 TB 的工作集内存。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 | Leela Kumili

译者 | 平川

Cloudflare 重新设计 了其 1.1.1.1 解析器所使用的 DNS 缓存的内存表示，将每个条目的基准空间占用减少了 56%，并在整个服务器集群中释放了约 100 TB 的工作集内存。Cloudflare 对 DNS 平台 Big Pineapple 做的这些改动，使缓存插入吞吐量提高了 43%，并将查询延迟降低了 19%。

在任何时刻，Big Pineapple 都存储着超过 2500 亿个 DNS 缓存条目。Cloudflare 系统工程师 Sebastiaan Neuteboom 在 LinkedIn 上这样描述了这一成果：

> 能节省 100 TB 的内存，这可不是每天都能遇到的。

这项工作对 Rust 的缓存表示形式连续进行了五次迭代优化。Cloudflare 首先将插入后固定不变的数据类型从 Vec 和 String 替换为 Box<[T]> 和 Box，使得每个条目节省了 64 个字节，而整个集群累计节省了超过 15 TB 内存。随后，他们将应答（answer）、权限（authority）及其他记录合并为一个带有紧凑偏移量的列表，将布尔值打包成位标志，并省略了与查询域名匹配的所有者名称，转而通过缓存键进行重建。最大的挑战在于 Rust 枚举：Cloudflare 最初尝试对较大的枚举变体进行装箱（boxing），但独立的内存分配不仅增加了开销还降低了内存局部性。

对于这种权衡，一位 Reddit 评论者 是这样总结的：

> 许多这种类型的内存优化技巧只有在达到 Cloudflare 的请求量级别时才能发挥作用；在规模比较小的情况下，将变体进行装箱所造成的额外间接访问，对缓存局部性的损害可能大于其实际益处。

Cloudflare 的最终设计采用 DNS 有线格式，将记录数据存储在连续的字节缓冲区中。这既消除了枚举和按记录分配的开销，又提高了局部性。常用的记录类型还可以直接复制到响应中，而包含域名的记录仍然需进行解析以实现 DNS 名称压缩。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=01a977a4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNiaaia8suwkQSbyXBQjTzWBUAWQg2QrVmzLS0x1qXqXh7ebGm2AJ92jXMlma9p3ekAdaIsia21jTnCx5nOWOh9kKFkEWab9ibD12F4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Cloudflare 的 DNS 缓存使用 DNS 有线格式将记录数据存储为连续的字节缓冲区（图片来源：Cloudflare 博客文章）

该方法与其他递归 DNS 解析器所采用的缓存架构有所不同。例如，Unbound 维护着独立的消息、RRset、键和负缓存，其缓存大小和分块设置均可配置；而 PowerDNS Recursor 则使用多种缓存类型，包括数据包缓存和记录缓存。相比之下，Cloudflare 的工作重点在于减少单个缓存条目的表示和分配开销。

该优化已于 2026 年 5 月 18 日至 7 月 6 日期间在生产环境中全面部署。在 p99 水平下，每个实例的驻留内存从 9.3 GB 降至 5.3 GB，而在 p90 水平下，内存消耗从 6.5 GB 降至 3.8 GB。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=45fc9f5b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNgLqzia0CPMCkOIzs2Q0OnhNGIyYeRv02JicZsgfwwY4wlhiaAvfRU8GlOLXv0lRMCURv7HGBDoCdVl94BOD59KHqnE2e1UqGnBnY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Cloudflare 生产环境内存使用图（图片来源：Cloudflare 博客文章）

基准测试显示，每个条目的内存占用从 953 字节降到了 420 字节，内存分配从 1.1 KB 降至 461 字节。插入吞吐量提高了 43%，查询延迟降低了 19%。在整个集群中，这些改动释放了约 100 TB 的工作集内存。Cloudflare 计划利用这部分内存来增加缓存容量，而又不增加整体内存消耗。

原文链接：

<https://www.infoq.com/news/2026/09/cloudflare-dns-cache/>

声明：本文为 InfoQ 翻译，未经许可禁止转载。

点击底部********阅读原文********访问 InfoQ 官网，获取更多精彩内容！****

今日好文推荐

[Meta 新模型杀回AI第一梯队，Alexandr Wang 亲述 Muse 7个月翻身内幕](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651294890&idx=1&sn=848d1b525d42640af8cf55e79a65d4b1&scene=21#wechat_redirect)

[软件完蛋了吗？REA三天狂揽12万星：无需源码，Agent就能克隆一切软件](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651294836&idx=1&sn=b9c9523d4298f69b3eb4ea743c2329ae&scene=21#wechat_redirect)

[DeepSeek被曝新融资至少800亿；微软发布类Jev决策模型，速度约GPT-6 Sol 35倍；Node.js之父加入Cloudflare，Deno一年后停止开发｜Q资讯](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651294780&idx=1&sn=22f666e51650d071d09c0df32d7bf7b3&scene=21#wechat_redirect)

[Meta、OpenAI、Google集体杀入，个人Agent一夜爆红：YC CEO说真正的 AGI 已经在你电脑里](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651294765&idx=1&sn=f49a9a475ab611e59a6b7bf8bd08ec84&scene=21#wechat_redirect)

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ecae54c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif)**

[阅读原文](https://www.infoq.cn/article/XWJ8G6GaFmNL74xpSgjU)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=c1f9cc36&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651294925%26idx%3D4%26sn%3D7c6c497f9f71a446b6793072d2fe51e4)
