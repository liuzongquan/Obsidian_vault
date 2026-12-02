---
title: "Uber 工程团队用配置驱动的 Flink 平台 IRIS 实现闸机自动放行，已接入 19 座机场，新接入从八周降到两周\n\n往返机场往往是行程里最烦的一段。Uber 工程团队介绍了名为 IRIS 的实..."
source: "meng shao(@shao__meng)"
category: "综合"
score: 62
published: "2026-12-02T09:45:57+08:00"
link: "https://x.com/shao__meng/status/2127942311636275674"
tags: ["Flink", "IRIS", "机场闸机"]
---

# Uber 工程团队用配置驱动的 Flink 平台 IRIS 实现闸机自动放行，已接入 19 座机场，新接入从八周降到两周

往返机场往往是行程里最烦的一段。Uber 工程团队介绍了名为 IRIS 的实...

Uber 用配置驱动的 Flink 平台 IRIS 实现机场闸机自动放行，已接入 19 座机场。

[阅读原文](https://x.com/shao__meng/status/2127942311636275674)

## 内容

Uber 工程团队用配置驱动的 Flink 平台 IRIS 实现闸机自动放行，已接入 19 座机场，新接入从八周降到两周  
  
往返机场往往是行程里最烦的一段。Uber 工程团队介绍了名为 IRIS 的实时、可配置流式平台：车辆靠近出入口，闸机自动打开，停车费在后台完成，双方被引导到专用上下客区域。平台底层基于 Apache Flink。从 2024 年底到 2026 年 8 月，已有 19 座机场接入自动进出，并成功分发了数百万次机场行程，接入规模达到每秒数百次行程。  
[uber.com/us/en/blog/str…](https://www.uber.com/us/en/blog/streamlining-the-airport-experience/)  
  
# 先要同时改掉两侧的摩擦  
  
过去在不少机场，司机必须先自行支付停车费，再联系 Uber 客服报销，也会因此不太愿意接机场单。乘客若在入口排队过久，等待会变长，高峰时还可能取消，或找不到足够的车。工程团队与运营、商务拓展一起划出了三块改进：  
1. 专用上下客区域（PUDO）：设立标识清楚的 Uber 车辆专区，减轻路边拥堵。  
2. 车辆自动放行：由 IRIS 对接机场门禁，按车牌识别，只放行当前有进行中行程的车辆。  
3. 简化支付：从司机垫付再报销，改为由 Uber 直接、集中结算。  
  
IRIS 负责自动放行，并标准化新机场接入。  
  
# 五层流水线，把行程事件送到闸机  
  
IRIS 在 Apache Flink 上做成多段流式管道，用 Apache Kafka 作为接入源。过滤、补全、状态和分发终点都可以写在 YAML 配置里，不必改代码。  
  
事件依次经过五层：  
1. 接入。行程被指派、取消指派或取消时，大约每秒消费 1,000 条 Kafka 消息；到达时间更新达到每秒 12,000 条事件。  
2. 过滤。先按配置丢掉与特定机场市场无关的数据，再用地理围栏服务确认 GPS 是否落在机场范围内。  
3. 补全。向车辆服务查询车牌，向证件服务查询司机许可，拼出行程的完整数字身份。  
4. 状态管理。事件可能乱序，比如取消先于指派到达，因此用 Uber 的分布式 NoSQL 存储 Docstore 跟踪每次行程的真实状态。  
5. 分发。通用 REST 客户端与机场握手。无论对方用 OAuth2、mTLS 还是 Basic Auth，都由 AirportBaseClient 屏蔽差异，并经审计层记录。  
  
# 把差异推进配置之后，接入明显加快  
  
传统上接入一座新机场可能要花几个月。把逻辑搬进 YAML 后，每次接入的代码量减少了约 90%。原先管道写死，每座新机场要 8 周甚至更久；现在新供应商约 2 周，同一供应商下的机场只需几小时。实时到达时间更新大约每分钟 100 万到 200 万条，机场却只关心少数显著变化。他们做了按成本从低到高排布的三段式管道：先在内存里拦截，再做 Docstore 增量过滤，最后限流。大约每分钟 150 万条事件最终变成大约 5 次接口调用，过滤掉 99.9997%，Docstore 读取降到大约每分钟 50 次。同时读多个 Kafka 主题再加上重试队列，还可能出现取消先于指派，或过期车牌给错车开闸。他们用 Docstore 上的状态机在分发前确认真实状态，并配上重试队列和死信队列，一条坏记录不会卡住管道，也不会送到机场。每个新接入还会自动带上 M3 指标和动态 Grafana 看板，上线当天就能观察。  
  
目前欧洲、中东、非洲以及拉美的机场已在使用。自动进出再配上更清楚的引导、现场标识和专用上下客区，停车费也可以批量处理。下一步是把自助能力做给内部团队和外部合作方，并对接更多机场侧技术。

![Tweet Image](https://pbs.twimg.com/media/HYf4PTCa8AAUWAA.jpg)

![Uber Engineering](https://pbs.twimg.com/profile_images/1192909783856103427/6A4s8gW2_normal.png)

Uber Engineering@UberEng

Different airports. Different access systems. 90% less integration code.  
  
Learn how Uber engineers built IRIS to connect real-time trip data with airport systems through a shared, configuration-driven streaming platform.  
  
 ⬇️ [uber.com/us/en/blog/str…](https://www.uber.com/us/en/blog/streamlining-the-airport-experience/)

[🔗 View Quoted Tweet](https://x.com/UberEng/status/2127833123820085441)

💬1🔄0❤️1👀703📊1
