---
title: "刚刚，DeepSeek又掀桌了！开源推理引擎"
source: "夕小瑶科技说"
category: "综合"
score: 86
published: "2026-10-20T19:03:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIwNzc2NTk0NQ==&mid=2247622545&idx=1&sn=c37ea1ceeff0497f207480f51f6420d7"
tags: ["DeepInfer", "deepseek-recipe", "推理框架"]
---

# 刚刚，DeepSeek又掀桌了！开源推理引擎

DeepSeek开源内部推理框架DeepInfer与生产级Token编解码组件，兼容英伟达与昇腾平台。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIwNzc2NTk0NQ==&mid=2247622545&idx=1&sn=c37ea1ceeff0497f207480f51f6420d7)

## 内容

原创 丸美小沐 2026-10-20 19:03 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2be27fae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0hd8MxUumHM4Fq75fsH8SjwImfE71vXWbXEb9kX0Vu6ibZJMxe2qoyhLhmjiboZ8q1GbPda4lwnSDveAGXdl6gLXglEWEGeo4alEA3NNnJzqY%2F0%3Fwx_fmt%3Djpeg)

刚刚，DeepSeek开源推理框架，再次震撼AI圈。

> 「为善与众行之，为巧与众能之。」

DeepSeek官方博客用这句话开场，宣布全面开源内部推理框架DeepInfer，同步开源生产级Token编解码组件deepseek-recipe。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6177fe44&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F0hd8MxUumHNaeSBzskxOHx8AJLM1ibnBiaXtiaeyNwAs0Hwqpw3vBTT0DHmt0YMMyhBMPficgysPHb3sN3bDvialT8J51RkicVMSj4peg5DGLRSec%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

> * **DeepInfer：**
>
>   <https://github.com/deepseek-ai/DeepInfer>
> * **deepseek-recipe：**
>
>   <https://github.com/deepseek-ai/deepseek-recipe>

消息一出，技术社区就已经炸锅了。

不少开发者直呼，真的有被DeepSeek的开放精神深深震撼。。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9776e9ef&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F0hd8MxUumHNkSkahl8kgX5j1hZicZqwKpwYvV57fcSUHqCJoCWHN0Qy6S73x8p9UgK4sNy530sgRZ3m1ibYpLMAZriaAU3QhLic9c1iagjDmTzS4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这可是模型的**推理框架，属于提升模型推理效能的核心技术。**

就这么，水灵灵的开源了。。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cc090175&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0hd8MxUumHO79cibXm8vHIZybV65k2kofARwbm3xC5TXDo39pB4yKj5DNyqiboJbc67ZeVsvuoqI0Rlr256eYTcJ725vEFc1ec3iaJPGbFsQsk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

DeepSeek官方博客表示：

> 我们希望通过分享内部的部署经验，帮助开发者与企业组织优化大规模推理的吞吐与延迟，从而高效构建私有化及公有云部署，降低算力成本、减少能源消耗，让智能以更低的价格触达更广泛的人群，实现真正的大模型普惠。

啥是推理框架呢？

我们平时用 AI，最直观的感受往往是，出字速度，模型价格。

但在模型背后，当大量用户同时发来请求，服务器该先处理谁，计算任务怎么分配，多张芯片怎么配合？

这些事，很大程度上要靠推理框架来统筹。

如果把训练好的大模型比作一位名厨，那推理框架就是整间餐厅的后厨调度系统：当成千上万个用户同时点单，服务器该如何分工处理请求？

## ◈DeepInfer

**DeepInfer这次公开的，正是其中一套已经用于DeepSeek自家服务的工程实现。**

它集成了高性能算子和经过优化的推理引擎，支持分布式推理、推测解码、SWA Bounded Replay、结构化输出等能力，兼容英伟达与华为昇腾平台。

技术名字看着有点绕，但目标是统一的：

**让计算更高效，让生成少一些等待。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=54c1468d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F0hd8MxUumHMibPsXynHD1sHNKuqcpkRiapr756UO4l5v4BDxtdWliaJN0scaIibspLwMiauMed0TZvPudUiasDdhRXm0nt9rgoN1l68KNIFB6DVXE%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

此前，DeepSeek已经陆陆续续放出过FlashMLA、DeepGEMM、DeepEP等一系列单点算子库。

这次公开的 **DeepInfer**，直接把这些零散库组装成了整套工程框架。

具体来看，这次开源的DeepInfer主要有几个核心：

1. **核心算子与并行调度合一**

   把FlashMLA、DeepGEMM、DeepEP、TileKernels、DeepSelect及自定义TileLang算子打包进了统一的运行时里，内置注意力数据并行（Attention DP）、上下文并行（CP）和MoE专家并行（EP）及负载均衡。
2. **给生成加速的巧劲**

   支持DSpark与基于置信度调度的推测解码（先快速猜几个候选词再批量验证，默认最多一次猜5个），同时用SWA Bounded Replay（滑动窗口有界重放）截断长上文冗余计算，减少预填充阶段的工作量。
3. **确定性与结构化输出**

   支持与批次组合无关的一致性推理（Batch-invariant inference）和确定性采样，也能直接用正则表达式、JSON Schema或EBNF语法框住模型输出格式，省去开发者在业务层反复清洗格式崩溃的麻烦。
4. **同时兼容英伟达与国产算力**

   官方仓库明确列出了双平台支持。适配英伟达SM100架构GPU，也原生支持华为昇腾950 NPU。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=88dd648a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0hd8MxUumHNowNkia3yNUwQPS1IzSYaTsjx6oDeNWDsXrl30MStSYlO4fVq5wGhF6zwZevpPp77yRmh2UGZnvfOFxZxqZED50pGPxrWJ27zY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

根据官方放出的DeepSeek-V4.1-Flash实测数据（基于单Scale-up域内的4张SM100跑Prefill、64张SM100跑Decode），在128K长上下文场景下：

Prefill吞吐最高可冲上约29K tokens/s/GPU；

Decode阶段在每用户每秒吐字80 tokens的交互速度下，单卡输出吞吐也能达到约2200 tokens/s/GPU。

## ◈deepseek-recipe

与此同时，DeepSeek 还公布了另一块配套组件：**deepseek-recipe**。

很多企业在本地或云上把开源模型跑起来之后，经常会遇到一个坑：明明用的是同一个模型权重，自己搭出来的效果却好像比官方API“笨”一点。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0b71fe2e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F0hd8MxUumHMgxEEkAK2wJFWCMxysib5iaDEuFXUV2nlWxicT8O7Yx7GhlqQgGQ25zAAkl8j0Bib2vEUSDVials2rmkpvrqUaicUWiaicHMFiao1704H0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

病根往往出在请求前后的格式转换上。

这次同步公开的deepseek-recipe，干的就是“同声传译”的活。

它能把OpenAI或Anthropic等不同格式的API请求转换成统一的会话表示，严格按照DeepSeek官方逻辑拼好提示词、编码成Token喂给模型，等模型算完再原样解析回对应的API响应格式。

用官方的话说，**这能帮助社区在私有化部署时，拿到和官方API一致的体验。**

目前，DeepSeek-V4.1-Flash的大规模推理服务已经跑在DeepInfer之上；官方也明确表态，未来DeepSeek新模型的推理代码和后续优化都会在这个仓库里持续更新。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=eca8cbfa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F0hd8MxUumHPYIe4LBDNrhibUpgiaNgoibQhpnauNk6u2gsZGaOIPrucgyIn7Rt0ZUacNpd4YLLTZCFQPquIHIuZjicSkLK3cL48csItAuCcnBQY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

从开源模型权重、开源底层算子，到今天把推理框架和API编解码逻辑一并交出。

「为巧与众能之。」

这一次，DeepSeek 把支撑自家服务的工程经验，交到了更多开发者手里。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9545437e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5fknb41ib9qEyDKnkjcT4bd38ljNdEGscMzUYibunoJ8KWC3aUv6EUpdes1rbU2Kp7TQXqFwMicLuciaz9q7tiaI3UQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=7599c921&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIwNzc2NTk0NQ%3D%3D%26mid%3D2247622545%26idx%3D1%26sn%3Dc37ea1ceeff0497f207480f51f6420d7)
