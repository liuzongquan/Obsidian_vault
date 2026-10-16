---
title: "两名工程师、两个月、4 万行 Rust：DynamoDB 太贵又慢，Perplexity 决定自己造"
source: "AI前线"
category: "人工智能"
score: 76
published: "2026-10-16T11:49:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668457&idx=2&sn=5bd61c4e51dcb3829c13022aa2744b03"
tags: ["CobbleDB", "Perplexity", "Rust存储"]
---

# 两名工程师、两个月、4 万行 Rust：DynamoDB 太贵又慢，Perplexity 决定自己造

Perplexity自研Rust键值存储CobbleDB替代DynamoDB，批量读取延迟降5倍、存储费降20%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668457&idx=2&sn=5bd61c4e51dcb3829c13022aa2744b03)

## 内容

AI前线 2026-10-16 11:49 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9515dfd3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlYDricib2fsm6DwrIkA6arDeQlPDiacrweJm3iaaaq3pFoQDGpwnSJa6q4y8ASV1WeTW4K8fSEBjp7OIqNKWPkSTeexk7JdlFOm5qgXlGgB9I5A%2F0%3Fwx_fmt%3Djpeg)

Perplexity 已将其核心搜索服务层从 Amazon DynamoDB 迁移到 CobbleDB，这是一款 使用 Rust 编写的内部自研分布式键值存储。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=40fa337c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FlYDricib2fsm78Urpsk3FOr5cPlOiaAYWBUr6MibxkxMH1gWuHIIibZ2lCeleJxcKhS7flMbcX6xnQNHpkyDBK4IDfYQeSk2BsEXSvl6ic3SY4VEI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

作者 | Olimpiu Pop

译者 | 田橙

Perplexity 已将其核心搜索服务层从 Amazon DynamoDB 迁移到 CobbleDB，这是一款 使用 Rust 编写的内部自研分布式键值存储。此次迁移旨在解决高查询量下向大语言模型提供数千字节文档批次所产生的严重延迟和成本瓶颈。通过将持久化文档存储与热数据层检索解耦，工程团队将批量读取延迟降低了五倍，同时使整体存储费用至少下降了 20%。

人工智能答案引擎的读取模式与传统文档搜索不同。发送到 Perplexity 的每个查询会生成 100 至 120 个目标页面键，检索服务会将其拆分成多个包含 10 至 20 个键的批次并行处理。传统搜索引擎返回的是简短的元数据片段，而面向语言模型的检索则需要提取完整的分块段落和稠密向量嵌入，使平均记录载荷达到约 50 KB。

在每秒超过 20 万次请求的生产流量规模下，DynamoDB 按使用量计费的模式在经济上变得难以维持，因为 AWS 会对传输的每个字节计费。此外，DynamoDB 如同一个黑盒，内部的分区位置、内存缓存策略和副本路由均不可见。工程师无法避免由未缓存读取、跨可用区网络跳转或副本延迟引起的尾延迟峰值。分块算法更新或采用新嵌入模型后触发的重新处理作业，也会将大量写入直接推送到 DynamoDB，与实时用户请求形成嘈杂邻居争用。

为解决这些限制，Perplexity 将存储架构拆分为三个专用系统：负责持久状态管理的 Pillar、负责批量聚合的 Lorry，以及负责低延迟服务的 CobbleDB。

Pillar 基于运行在大容量机械硬盘上的 YTsaurus，维护网页元数据、段落和向量表示的版本化表族。YTsaurus 原子事务确保抓取更新、状态变更和导出队列一同提交。Lorry 充当无状态队列消费者，将 Pillar 的导出内容组合成与分区对齐的批量文件，把载荷存储到 Amazon S3，同时向 CobbleDB 发送元数据通知。CobbleDB 工作节点独立拉取并摄取这些 S3 批次，使热数据服务节点与写入密集型抓取管线完全隔离。

CobbleDB 是一个专门针对批量查找进行优化的分布式键值存储。每个分区维护三个副本，分布在相互独立的计算节点上。核心守护进程使用 RocksDB 作为嵌入式存储引擎，并结合内存映射缓存与本地 NVMe 固态硬盘。

无状态查询路由器将经过哈希处理的页面标识符映射到分区，并协调读取执行。为了尽量减少网络开销，路由器会将请求发送到位于同一可用区的节点副本。如果目标副本的响应时间升高，路由器会进行推测性对冲，同时向另一个节点上的备用副本发起读取请求。在每个节点内部，CobbleDB 通过 RocksDB 的批量 MultiGet 接口同时检索多个键，从而消除往返开销。

```
pub struct BatchedPageRequest {  
    pub keys: Vec<PageKey>,  
    pub zone_affinity: AvailabilityZone,  
}  
impl StorageEngine {  
   pub fn multi_get_pages(&self, keys: &[PageKey]) -> Result<Vec<Option<PageRecord>>, Error> {  
      let rocksdb_keys: Vec<&[u8]> = keys.iter().map(|k| k.as_bytes()).collect();  
      self.rocksdb.batched_multi_get(&rocksdb_keys)  
   }  
}
```

该数据库舍弃了标准的分布式事务协议和同步共识算法。由于搜索服务可以容忍轻微的复制延迟，各个副本会按照自己的速度异步应用更新，从而大幅降低运维开销。

在实际生产测量中，CobbleDB 将批量读取延迟中位数从 31.4 毫秒降至 5.60 毫秒，p90 延迟从 56.7 毫秒降至 9.77 毫秒，p99 尾延迟从 123 毫秒降至 24.2 毫秒。处理最大 100 KB 载荷的合成基准测试表明，在每秒最多 50 万次请求的规模下，其吞吐量仍能保持稳定。

该架构也带来了不可忽视的权衡。用自建系统替换全托管云数据库，意味着节点生命周期管理、备份验证和分区重新平衡都将完全由内部站点可靠性工程师负责。由于各个副本摄取批量文件的时间间隔不同，应用程序还必须能够承受最终一致性。

该公司首席执行官 Aravind Srinivas 表示，CobbleDB 由约 4 万行 Rust 代码组成，两名系统工程师与一个自主 AI 编码智能体集群配合，在两个月内完成了构建。这些 AI 智能体负责集成测试、构建监控和运维手册。Perplexity 表示，计划在即将发布的版本中开源 CobbleDB 代码库。

原文链接：

<https://www.infoq.com/news/2026/09/cobbledb-perplexity/>

声明：本文为 InfoQ 翻译，未经许可禁止转载。

点击底部********阅读原文********访问 InfoQ 官网，获取更多精彩内容！****

****![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=d52c6678&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlYDricib2fsm6GqibGbLF4QLwupRK0rpDia7ehT8gA7TayiarEJ86HwWd00rMicRuuHBaicZtMkXodB6ZZIUaVrP155tGmKPrC3xLS7ursfyQlaYhc%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D6) 会议推荐****

QCon 全球软件开发大会·2026（上海站）将于 10 月 22 日—24 日举办。本届大会聚焦 Harness AI 时代的工程实践，从「构建 AI」到「驾驭 AI」，围绕 AI Native 架构、Agent Runtime、AI Infra、Agent 安全与可观测、Loop Engineering、具身智能与世界模型等热门技术方向，邀请全球技术社区与产业一线实践者，共同分享 AI Native 时代最具价值的工程经验。查看更多详情可扫码或联系票务经理 18514549229 进行咨询。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=7c292fce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNjQe3Js7ick93Qqicic26VfbKATUIYdfhveOEUMOQ0zbCuShGe1oxlJibhd3zvND081fSF85pHia9cMnLwJqh7BUEwPaViaRUwCty4icc%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D36)

##### 今日荐文

[黄仁勋谈中国 AI 公司：算力越缺，越逼着他们把架构做到极致](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668393&idx=1&sn=6985e0e7e56c8102274e28ccdadc8335&scene=21#wechat_redirect)

[刚刚，千问办公杀入电商经营！3万开店成本压至几百元，一个Agent接管多平台生意](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668367&idx=1&sn=8582020e055aa13013389c6236e265dd&scene=21#wechat_redirect)

[刚刚，谷歌Gemini 4全面开火：API限时半价、缓存直降95%，自建仿真教会机器人连中7球](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668357&idx=1&sn=1484d4a849adef1aaa4f2baf97203f91&scene=21#wechat_redirect)

[小扎打赢AI翻身仗？空降新模型长程编程夺冠，3D实测却惨遭打脸](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668300&idx=1&sn=3988c642b8d7df3b5cdd74746bb564af&scene=21#wechat_redirect)

[17 年谷歌老兵揭秘 Gemini 研发内幕：鼓励团队说出坏消息，产品不好就不发了](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668209&idx=1&sn=0d0c2965a74b1264d062b9b2707e42fb&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=d95b2fe8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZBjVrHIdkOnuwJnWZEgj3C0zJnf1iaYSvWWIkchT1kR9m13cSrszq2icExufMBR3wanOGRM3glOY8Z5RribVVsMUA%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D2)

你也「在看」吗？👇

[阅读原文](https://www.infoq.cn/article/4AMw7Bt3UHqw48qmQTpS)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=e9ce0ed0&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU1NDA4NjU2MA%3D%3D%26mid%3D2247668457%26idx%3D2%26sn%3D5bd61c4e51dcb3829c13022aa2744b03)
