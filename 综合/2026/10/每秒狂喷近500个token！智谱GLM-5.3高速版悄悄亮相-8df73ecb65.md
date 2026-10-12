---
title: "每秒狂喷近500个token！智谱GLM-5.3高速版悄悄亮相"
source: "智东西"
category: "综合"
score: 80
published: "2026-10-12T11:45:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA4MTQ4NjQzMw==&mid=2652811698&idx=2&sn=178f115d7338f793887f56a17a8573fb"
tags: ["GLM-5.3", "490 tokens/s", "ZCode"]
---

# 每秒狂喷近500个token！智谱GLM-5.3高速版悄悄亮相

智谱在ZCode中灰度测试GLM-5.3 HighSpeed，输出速度超490 tokens/s，号称数倍于主流模型。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA4MTQ4NjQzMw==&mid=2652811698&idx=2&sn=178f115d7338f793887f56a17a8573fb)

## 内容

原创 陈骏达 2026-10-12 11:45 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a0ceb320&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F8Eyv4o4Acuraich5dKY0U2jtWrXXWNat2TyxUyt2K8BIE836DCVa5GUIlhL1LsRlW3LJ3KfVrlNyVr1ubvMia02rficwLr8QJYqqkHbe6A9TvY%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=091684fa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4Acuo9NjkwjQ0jUdRjGZvjXFRAUF4p4lDj0Qib7yKvbkxer5E1KiajicVh6GINDlqllXOq2kVodVul4FKKn03UoXQ6gpz1xwyibzwvaBI%2F640%3Ffrom%3Dappmsg)

**给写代码的过程“开倍速”。**

**作者 |**陈骏达

**编辑 |**李水清

智东西10月12日报道，近日，智谱在其AI编程工具ZCode中，悄然开启了高速旗舰模型GLM-5.3 HighSpeed的测试。

X平台上的AI编程博主Leo爆料，他已经灰度到了这款模型，其输出速度竟然可以超过490 tokens/s。

每秒490个token是什么概念？目前，大模型API评测平台AI Ping的数据显示，**DeepSeek V4.1 Flash官方API的输出速度为121.34 tokens/s**，而智谱官方的**GLM-5.3 API速度为70.84 tokens/s**。也就是说，GLM-5.3 HighSpeed达到了数倍于当前国内主流模型的速度。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3e0a4e49&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4Acur2qibhYA1bs2IfkjqjMM6DqwLia7DyBib8Jr1dBTCrvu1VOzmOlx6pmB6cTic4cwIeHFtGia3FleloGJ4qdF0ibYqFdI9BhoFIbrw4A%2F640%3Ffrom%3Dappmsg)

GLM-5.3 HighSpeed目前只对ZCode订阅用户随机开放，也没有明确的内测申请入口。它在内测展现出的飞快速度应该也只能作为参考，最终还是得看实际上线后，对外规模化提供服务时的速度。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8d1581f2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4Acurnc3vk0ok8Ss5A2C3evN6zba84d3BB6zeEauGIqrtOJzJWicCKk5S8ZcCmcg8rHokKibNibA6flyZ3kBw8y28tw1pTLtgbT4jZ7c%2F640%3Ffrom%3Dappmsg)

▲ZCode灰度测试GLM-5.3 HighSpeed（图源：X平台@leo114119）

其实，GLM-5.3 HighSpeed在一个月之前就出现在开源编程智能体Pi harness的官网上，这个模型的输入输出价格尚未披露。

从模型基本信息来看，GLM-5.3 HighSpeed拥有100万个token的上下文窗口，最多可以一次性输出131072个token，这和GLM-5.3的信息一致。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d7ab864b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcuooangicydDfl5lWayd8uKRKZM4fex3vA8CAQUiaUpNbADsYdJ4hCTOlgrWvKPgoWXcdRsWYFTPHZrcMxI4X6OlLPYyq8XdnBibIE%2F640%3Ffrom%3Dappmsg)

这不是智谱首次推出高速旗舰模型。今年5月，GLM-5.1就曾推出一个面向部分企业用户的高速版API“**GLM-5.1-highspeed**”，模型输出速度达到400 tokens/s。

当时，智谱展示了高速模型在实际生产场景的价值。一个Coding Agent任务往往需要经历数十轮模型调用，单轮响应只要慢上几秒，整体耗时就可能拉长十几分钟。

更快速的模型能给写代码的过程**“开10倍速”**，模型能够一边理解工程上下文，一边持续生成代码与修改方案，用户刚输入需求，函数、接口与调用链已经同步展开，迭代速度明显提升。

这种输出速度主要来自于软硬件基础设施的优化。此前，GLM 5.1 Highspeed模型API是由**智谱GLM团队与TileRT团队**联合打造的，这一API在推理引擎、调度系统与底层基础设施三个层面进行了系统级优化：

在推理引擎层，研究团队针对GLM-5.1的架构特点，重写了核心推理路径，有效提升了单卡吞吐能力；

在调度系统层，他们通过动态批处理、请求合并和KV缓存调度优化，显著降低高并发场景下的尾延迟；

最后，在基础设施层，团队围绕推理集群部署、网络链路、负载均衡进行协同优化，确保高速的输出成为稳定可用的生产级能力。

TileRT的核心思路是**放弃传统Runtime层的动态算子调度，把整个推理计算图在编译期静态编排成一个常驻GPU的persistent Engine Kernel**，从而把调度、访存和同步开销压到最低。

如今，提升模型推理速度已经成为不少厂商关注的重点，除了推出专门的快速模型之外，把旗舰模型的速度再拔高一个量级也正成为新的竞争方向。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=30f34285&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4Acuo6QgWG1khhLzE6v3PcF48D8flNzoAeUCdqI0mCAhIT26HPvPDUqbiakqAM69eqdybFLS7vIAr93sqlVgYwl5ssZicgBWvNnPlDA%2F640%3Ffrom%3Dappmsg)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=d33ab484&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcuqZuDu2Z1Oe1CEyjNsfeWcc9aHicLohgXqVfonABykzVeaeNpvGq5TwQ8Qjia8xjYalBWfglds3EHeK3oG6IWq0PXbs7Nd6AicQe0%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5e546a9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuqiaapbolVfMMUYI0ib8ia2Tib5BpOk9j7YGggribDcncrHRIhibIraw64f8icfWdicSrZS6pmBa7ohshBfOAUxgmz6ZhkNicMNChzaz66c%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=acc98126&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuqtCJxelvJpo8AQmdxxmXiag8mVxjooNuEplw0PkJS58UIohucjFm5ODlMq41Z0atyCZNeINXZBbkf6YO82Zqm4iaGnjMVPic48ibs%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5e546a9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuqiaapbolVfMMUYI0ib8ia2Tib5BpOk9j7YGggribDcncrHRIhibIraw64f8icfWdicSrZS6pmBa7ohshBfOAUxgmz6ZhkNicMNChzaz66c%2F640%3Ffrom%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=82072caa&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA4MTQ4NjQzMw%3D%3D%26mid%3D2652811698%26idx%3D2%26sn%3D178f115d7338f793887f56a17a8573fb)
