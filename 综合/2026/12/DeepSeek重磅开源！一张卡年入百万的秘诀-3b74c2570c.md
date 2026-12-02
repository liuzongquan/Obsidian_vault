---
title: "DeepSeek重磅开源！一张卡年入百万的秘诀"
source: "Datawhale"
category: "综合"
score: 84
published: "2026-12-01T23:59:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247730971&idx=1&sn=a737469962fd198bb470f6c62cdf1ba8"
tags: ["DeepInfer", "昇腾950", "V4.1 Flash"]
---

# DeepSeek重磅开源！一张卡年入百万的秘诀

DeepSeek开源DeepInfer推理框架在华为昇腾上的生产级代码，并公布V4.1 Flash线上数据：缓存命中率97.2%、首Token延迟277毫秒、单路138 Token/秒。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247730971&idx=1&sn=a737469962fd198bb470f6c62cdf1ba8)

## 内容

原创 Datawhale 2026-12-01 23:59 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f4a63ea1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FzW6S9vt0cSibYkxeSAeGCXryE3tXciadj5M8ibqrmUtibCsc1HBice1NFS1K3icsrVEDddYJme84kSVf4pqyjkpQJD536LA2P9YibwBTqZy1ia34pz8%2F0%3Fwx_fmt%3Djpeg)

Datawhale干货 

**最新发布：DeepInfer（昇腾生产级推理代码）**

**一张国产卡，每小时能跑出约 118 元收入。** 如果每天 24 小时都能维持这个水平，按 365 天算，一年就是约 **103 万元**。

就在刚刚，DeepSeek 公开了自家推理框架 DeepInfer 在华为昇腾上运行的一批生产级代码，同时公布了 V4.1 Flash 的线上运行数据。前面说的 118 元，就是按当时的线上流量和闲时 API 价格折算出来的单卡每小时收入。

在华为昇腾 950DT-PC16 UBL128 上，每个请求的平均输入长度接近 10 万 Token，首 Token 延迟的中位数为 **277 毫秒**，单路输出速度约为**每秒 138 个 Token**。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=bfbfe41e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FzW6S9vt0cSictW8INpbJluia83icwIib0I3myYM7j1hRCAgFlV1kamcemWT9tPzLwdXsZicgtwkWWBOG8X1eZzICIKoGFkMcSicJPRzPe1No8axco%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

把 10 月的开源说明和这次的更新记录放在一起看，整个过程就清楚了。9 月底，DeepSeek 先开源了昇腾上的注意力算子和通信库。到了 10 月，DeepInfer 已经能在昇腾 950 上做离线推理。现在，开发者可以顺着这批新代码，看看在线上请求接连到来时，DeepSeek 是怎么减少计算开销、缩短等待时间的。

一、近 10 万 Token 的请求，怎么做到 277 毫秒出首字

先看一条请求怎么跑。比如你拿一份很长的文档问 DeepSeek，接着又追问一句。第二轮请求里，输入既有新的问题，也有前面那份文档和对话历史。模型要先处理输入，再一段段生成回答。这两个阶段分别叫 Prefill 和 Decode。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=348cd19a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FzW6S9vt0cS8rcXHJLWL1mwUQDqQv2iaicxNLEJMcQw5JBHHgOyv4RxbQtODqYLkT47ffGumvdapjq1m3VydEwR6ZH3MjMZE7n8vrWsjavU7K0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Prefill · 已经算过的前缀可以复用

前面那份文档没变，输入前缀能匹配上，之前的计算结果又还在 KV 缓存里，模型就可以接着处理后面新增的内容。DeepSeek 公布的这批线上流量，平均输入缓存命中率是 97.2%。近 10 万 Token 描述的是请求有多长，命中率决定了其中有多少可以复用。

同一张表里，DeepSeek 把输入处理吞吐记了两遍。每卡每秒处理约 2.6 万个 Token，按未命中缓存的部分计。把命中缓存的输入也计入，每卡每秒约 93 万个 Token。下次看到这个数字，先看看吞吐统计里算进了哪些输入。

Decode · 首字出来以后，还要继续生成

277 毫秒量的是用户等到第一个 Token 的时间，约 138 个 Token 每秒量的是单路输出有多快。对写长报告的人来说，后一个数字会影响整段回答多久能看完。服务端还会另算每张卡同时处理多路请求的吞吐。单路速度和每卡吞吐，回答的是两个问题。

二、DeepInfer 这次具体改了哪里

线上请求一多，耗时会出现在卡内计算、卡与卡之间的数据搬运，也会出现在一批请求做完、下一批还没接上的间隙。翻开 DeepInfer 的更新记录，这些地方都有具体改动。

把注意力里的几步计算合到一起

更新里有昇腾 950DT 的融合注意力实现。注意力计算要让模型判断输入里哪些位置和当前内容有关。多个计算步骤如果各自启动，中间结果也得在步骤之间读写。融合算子把其中几步放进同一个算子执行，可以减少这类开销。

给忙不过来的专家模块换个位置

V4.1 Flash 是 MoE 模型，也就是把模型的一部分计算交给不同的专家模块。不同输入会调用不同专家。某个专家收到的任务多，它所在的卡就可能拖住整批请求。DeepInfer 可以调整专家在卡上的分布，这次又用 UDMA 优化了重新分布时的数据搬运。

上一批还在收尾，下一批已经开始算

仓库里有一项很容易看懂的改动。Prefill 的后处理可以和模型计算重叠执行。等上一批做完所有收尾工作再启动下一批，卡就可能有一段时间在等。把两件事叠起来做，下一批可以更早开始。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ccd87ca9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FzW6S9vt0cSic3v39AXSicZTlMFv4ldwPq3ZI863m0JM01FYCU2Rf49uDwfJAhTDYMLXY0zicU6GMvZic5EF7BqSicZDCPYCBUicfMnj3zdAES5sic4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

代码到手，先跑一遍离线推理

想看这次开源到底给了什么，可以从 GitHub 仓库的 README 和离线示例入手。昇腾端的这条路径面向 ARM64 主机上的昇腾 950，仓库列出的软件环境包括 Linux、GCC 13 或以上、Python 3.12 和 CANN 9.3。

第一步 · 获取 DeepInfer 源码

git clone <https://github.com/deepseek-ai/DeepInfer.git>  
cd DeepInfer

第二步 · 切到昇腾后端，运行官方示例

按 README 建好 Python 环境后，可以用下面这几行构建并启动离线示例。默认示例加载的是 DeepSeek-V4.1-Flash-1017。

export DEEPINFER\_ACCELERATOR=ascend  
./build.sh  
python examples/offline\_inference.py

第三步 · 对照部署问答，补齐在线服务

如果要接实时流量，官方文档还列了几项要自己接起来的工作。要有 KV 缓存系统，让后续请求能复用已经算过的前缀。还要部署视觉编码、Prefill 和 Decode，并在相应的副本之间分配请求。仓库给出了离线示例和引擎侧的实现，部署问答可以用来了解 DeepSeek 在线上怎么做这些事。

DeepSeek 同时披露，按闲时价格和当时的流量条件，昇腾每卡每小时对应约 118 元收入。那是按特定负载估算的收入，设备、用电和运维还要另算。做自己的压测时，值得先各跑一组重复前缀和全新长输入，分别记下首 Token 延迟和持续输出速度。这两组结果离得多远，会直接影响你给同样的请求量配多少卡。

![图片](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247730971&idx=1&sn=a737469962fd198bb470f6c62cdf1ba8)**一起“**点****赞”****三连**↓**

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=cb277d4d&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIyNjM2MzQyNg%3D%3D%26mid%3D2247730971%26idx%3D1%26sn%3Da737469962fd198bb470f6c62cdf1ba8)
