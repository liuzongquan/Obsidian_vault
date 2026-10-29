---
title: "拆解小红书存储底座 01｜多源数据传输总线 RedDTS 2.0"
source: "小红书技术REDtech"
category: "技术工程"
score: 66
published: "2026-10-29T18:03:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247496885&idx=1&sn=fcecfc62b3f876191ebaf931ace2ecc4"
tags: ["RedDTS 2.0", "数据传输总线", "多源接入"]
---

# 拆解小红书存储底座 01｜多源数据传输总线 RedDTS 2.0

小红书介绍自研数据传输服务RedDTS 2.0，通过Reader/Storage/Writer三层架构统一多源数据流转。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247496885&idx=1&sn=fcecfc62b3f876191ebaf931ace2ecc4)

## 内容

原创 REDtech 2026-10-29 18:03 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c784a0dd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FP9Hs04VFGRnvamhpeKMSMw2Z13Obj7xYPZsqv8eeFAe01iaotg7zp0l7Rj4DlheUnZqSSu61eThYyLFAknp8ZGzKupUBoEV0pQIADDN95Ya0%2F0%3Fwx_fmt%3Djpeg)

一篇看懂 RedDTS 如何从单源传输走向统一数据总线，让多源数据高效、可靠地流转，支撑多样化业务需求。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=588ded39&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FP9Hs04VFGRmbTasSqNCDvK4NpDebq1STic6u63qdQvxm1ia2ot0QSYlFtOqCiaA7Ot6umTjfvZNp5p8miarkS5cJGmKu2lb0OGvUHZZe19PgJes%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**导读**

小红书的存储与数据库体系覆盖 MySQL、RedKV、Redis、ROS 等产品。数据源各有读写协议，业务又需要在它们之间以及不同地域之间迁移、同步和订阅数据。RedDTS 是这套体系中的数据传输公共能力：连接不同数据源，为各产品提供可复用的传输底座。

RedDTS 作为小红书自研的数据传输服务，提供数据迁移、同步与订阅能力。存储数据库团队从 2025 年 8 月开始，历时 6 个月完成 RedDTS 2.0 从 0 到 1 上线。本文围绕架构分工、关键取舍与数据传输实践，介绍数据总线的建设过程。

早期，小红书的数据传输能力主要围绕不同数据源和业务场景分别建设，分别面向不同数据源与传输场景，由多个团队独立建设与维护，运维体系与能力边界互不统一。但随着业务发展，数据传输共性问题需要各套服务解决，造成大量重复投入，交付周期无法匹配业务发展节奏。

为此，存储数据库团队提出了**架构融合、统一传输底座**的思路，解决数据传输中共性问题，各数据源适配接入，以实现**“一套架构、多源受益”。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ef570497&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRnYYdjZoFQouibHWQY3tiadcvOP9tQGJQl5W6E3ZjPHtW7DAIXibe4nS6boCBMbvXGoAIYMtjeiaGJ6VruEGIdkvOlOkwODNU2aicFg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

团队从两个维度重新定义数据传输服务：

* **对内**，以多数据源统一接入为目标，终结 MySQL / Redis / RedKV 等各数据源各自建设的碎片化局面；
* **对外**，以多区双向传输为需求，攻坚多区级联、弱网传输和数据冲突等核心难题。

设计了小红书数据总线服务（第二代 RedDTS），完成多项关键技术突破，实现数据“**接得进、存得住、传得快、传得对”。**

**01**

**接得进：架构融合，统一传输底座**

团队拆解了既有的多套数据传输服务（MySQL DTS、Gunyu、Replicator 与 Canal 等），发现不同系统的主干流程高度一致，都是“采集 → 传输 → 写入”，差异主要集中在日志格式、两端读写协议和治理方式。RedDTS 2.0 据此把系统重新抽象为 Reader、Storage 和 Writer 三层。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=57564926&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRnDOCKhKsrB6hq8mH6oUAa8G8qOPY5fXibfnx2DXw1YerghiaO1DuN2g6p0SOlmJLnJrwDg2CsAsVrClkmWXFibsLicX8Wwy3HOk9Y%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

* **链路抽象，统一主干：**传输链路统一为 Reader（日志读取）→ Storage（日志存储）→ Writer（日志写入）三层总线架构；
* **接入抽象，收敛差异：**制定统一数据格式与标准接口族，将数据源差异收敛至适配层；新数据源实现一组接口即可接入。

截至目前，MySQL、RedKV、Redis、ROS 等数据源已接入数据总线架构，覆盖同步、订阅、迁移等传输场景，实现了数据“接得进”。

**02**

**存得住：数据持久化，可回放可恢复**

业界多数数据传输框架无数据持久化能力，增量日志数据“即读即传、过后即失”，故障恢复完全受制于源端日志保留窗口。日志一旦轮转清理，链路失去续传锚点，只能全量重同步，恢复周期达小时级，并伴随数据丢失风险。

RedDTS 2.0 引入独立的 Storage 层，将“传输通道”升级为“带存储的总线”。日志一次采集、持久沉淀，以可靠存储为基础底座支持重复消费与故障自愈，采集与消费的生命周期也随之解耦。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9b486488&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FP9Hs04VFGRlk8N8OibnznBk6G9BT8IUuLLNYUqWd0pRZmaicb6Tafvw1WPYurW74QN2POxvAzCVqib0gZDasedD3lua0fsrVWRctF4SeO4DZn4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

但带存储的总线引入了新的工程约束 —— 日志数据长期留存推高存储成本，而实时传输要求读写低延迟。低成本留存与低延迟读写难以兼得，RedDTS 2.0 在 Storage 模块构建了**多级存储**体系。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b9d3b0db&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRnoicQ0SiapFQXkpo2whSEBVRcya1iciawVYrJQHXLeyJJxEFUQEV9Y4tN5J4Gr2s7icWYI6ZIQb556tiaZ79eawc5ibVTWHdpjeEsTcE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

* **L0 内存短期数据：**毫秒级读写，服务在线实时传输；
* **L1 本地化中期数据：**本地热数据层提供低延迟访问，服务高吞吐同步与追赶消费；
* **L2 对象存储远期数据：**冷数据层以低成本长期保留，服务故障恢复与数据回溯。

至此，日志数据留存不再依赖源端保留窗口，接入传输总线的 MySQL、RedKV、Redis 集群天然具备**7~15 天**增量日志持久化，并基于存储底座，衍生出数据恢复、数据迁移等解决方案，做到数据“存得住”。

**03**

**传得快：全链路传输性能优化**

接得进、存得住之后，数据传输进一步面临性能挑战：在跨地域传输场景中，高 RTT、网络抖动与带宽限制相互叠加，传输效率被急剧削弱，高峰时段同步延迟可达小时级。为此，RedDTS 2.0 沿“读取 → 存储 → 传输 → 写入”全链路逐段治理：**存储读取侧以预读消解磁盘时延，传输侧以压缩降低带宽占用，写入侧以无锁并发提升回放吞吐。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4056bef0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FP9Hs04VFGRlmTicG64OzOU5CIWAwWlCUpSH89KFL7UibFTnC475oAv9gicMScVZhP2ZytkUM6Dw3pqRo6PVx6MmicQzJ2cdJkrJ7Hd43OXUIl6k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

经全链路优化，极限场景下单任务传输速率达到**100 MB/s**（同城场景），性能对齐云厂商同类产品。核心集群跨区同步在高峰时段的数据积压得到消除，实现数据“传得快”。

**04**

**传得对：多区域防回环与错区写入保护**

吞吐提升后，在跨区双向同步中还需要保证两件事：**传输路径正确**，数据在多区级联流转中需杜绝环形回流导致的反复覆写；**落地数据不被误改**，各区已存数据不因错区流量而被错误覆盖。RedDTS 2.0 以防回环与错区写入保护两项能力分别予以应对。

**4.1 多区域防回环**

让数据仅送达目标区域，首先需要解决级联双向同步的回环问题：多区间双向流转时，同一份数据可能沿环形链路回流、覆写源数据。RedDTS 2.0 设计**级联双向同步方案**，以**“数据分区 → 血缘过滤”**机制治理环路，**在公司内首次实现多区域级联双向同步。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ca0b175b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRnh1SVDNcUT3zJHRHtrHhe7qLAiciaiaNwicGvhTusdH8ibicOlc2reUFQctbnwAdiawOwwUUaZaIjTt1EStjTRAfxbppm5UkjkW35DicQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**① 数据分区**

将多区机器与数据统一划分为**大区（vcr）→ 逻辑区（region）→ 逻辑机房（zone）**三层分区。数据在总线传输时，依据源集群的分区归属**自动附加地域标记**，业务零改造，每条数据都拥有确定的分区身份。

**② 血缘过滤**

每条数据携带**Source**（数据逻辑分区）与 **Path**（途经逻辑分区，逐跳追加）双血缘标记，若**目标的逻辑分区信息命中 Path，即判环丢弃。一套逻辑覆盖 MySQL / Redis / RedKV 数据源**，不依赖引擎内核标识（server\_id / GTID / 事务表）。

**4.2 错区写入保护**

数据沿正确路径落地后，还需防范来自流量侧的破坏。业务流量打偏至非归属区时，错区写入将覆盖正确数据，并经双向同步向其他区域扩散。业界通用解法为业务侧透传“单元 ID”实现流量纠偏，但社区业务历史架构缺乏该字段，改造成本极高、短期无法落地。RedDTS 2.0 提出新的设计路径：数据归属不由流量声明，而**在首次写入时由存储侧裁定**，将纠偏责任从业务层下沉至存储层，业务无需感知任何路由逻辑。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=01efec01&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FP9Hs04VFGRnrp9Eviccicdo1KWgaHWxazhicnNV9RWZSBOawGzfQ9AMBcgIVCu48vZNM0fCDelaeQHAhYjGS7NaWfA6Iy2owKr1opsxgxTK1JM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**错区写入保护：**

* **归属裁定：**数据首次写入时，存储 Proxy 依据当前地域自动注入归属标记，标记随数据一同持久化，归属关系自此确立；
* **归属校验：**后续变更请求自动附加归属校验，存储依据标记裁决变更是否生效；归属不匹配的变更不生效，**错区写入在存储层被拦截；**
* **多区一致：**RedDTS 跨区同步时透传归属标记，各区副本归属一致，任一区域的校验均基于同一份归属事实。

利用 RedDTS 2.0 建成多区级联双向互通，实现数据“传得对”。

**05**

**成效与未来展望**

存储数据库团队将原先分散建设的单数据源传输系统收敛为统一总线，统一了关系型数据库（MySQL）、KV 存储（RedKV）和缓存（Redis）的数据传输能力，跨产品、跨地域的数据传输能力由此成为公司可复用的基础能力，支撑新产品接入与业务扩展。

未来将继续扩大数据源覆盖，推进 RedDB、RedTable 等数据源接入统一总线，使更多产品共享多区级联、传输优化、日志接续和链路治理能力，减少各产品独立建设同类系统的投入，也为后续业务拓展和容灾建设提供统一基础。

///

**作者简介**

* 少平，小红书关系型数据库负责人。主要负责小红书关系型数据库相关产品技术体系建设和核心竞争力打造。
* 铂燃，小红书关系型数据库研发工程师。主负责小红书数据传输服务架构设计和体系化建设。

///

**部门介绍**

存储&数据库部，为小红书全业务场景打造行业领先的高可用、高可靠、高性能、低成本的存储和数据库类产品技术服务。团队致力于用精英化的组织和行业领先的技术理念，先于业务布局和行动，为公司业务的快速发展提供充足“弹药”，同时也让小红书存储和数据库成为行业该领域的标杆。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=149371a8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRndUcfV75icpE46dRdWlf2Qd4wHfxtKk9wiccNRjvkM5RMRoSceq0ND81axwKic3Cuvso1YHXicNfmrBK9aZiaiaITV5SYGBMT6EO8Y8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

精彩回顾：

[拆解小红书存储底座 00｜从孤岛走向融合：小红书存储与数据库架构进化](https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247496855&idx=1&sn=f426a8f58708ca0fbef34b7e3308e468&scene=21#wechat_redirect)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=eac3e2fe&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg4OTc2MzczNg%3D%3D%26mid%3D2247496885%26idx%3D1%26sn%3Dfcecfc62b3f876191ebaf931ace2ecc4)
