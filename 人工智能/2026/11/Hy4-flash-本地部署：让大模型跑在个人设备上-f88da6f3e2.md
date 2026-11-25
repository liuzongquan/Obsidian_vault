---
title: "Hy4 flash 本地部署：让大模型跑在个人设备上"
source: "腾讯混元"
category: "人工智能"
score: 85
published: "2026-11-25T14:42:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247499086&idx=1&sn=2621d76c5d058dc9b5b0236f602c4895"
tags: ["Hy4 flash", "AngelSlim", "GGUF量化"]
---

# Hy4 flash 本地部署：让大模型跑在个人设备上

腾讯混元通过AngelSlim开源Hy4 flash的GGUF量化权重，224B模型权重缩至约126 GiB，可跑在64GB Mac mini等个人设备上。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247499086&idx=1&sn=2621d76c5d058dc9b5b0236f602c4895)

## 内容

腾讯混元 2026-11-25 14:42 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=29c29252&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F7avdgR0YVzKAVDK8S8dQAHPicqWaDUtqHB1HqdqiapBGIoWzATaKIrqmj2gEN5ZYYJdvZeUhmQZxP7qg2X9Gp2kyhRgxmM5toVOiahibqXlOqdg%2F0%3Fwx_fmt%3Djpeg)

全部开源

今天，我们通过大模型压缩加速工具箱 AngelSlim 开源 [Hy4 flash](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247499006&idx=1&sn=519fe6d2987d39a281519089539a1f8d&scene=21#wechat_redirect) GGUF 量化权重及配套推理代码。

经过压缩和运行优化，Hy4 flash 这款总参数量为 224B 的模型可以部署到个人设备上——体积最小的版本，权重仅约为原始版本的 30%。此外，借助优化后的 Strata offload 框架，模型也可以在 64 GB 的 Mac mini 等设备上运行。实测数据显示，在配备 48 GB 显存的设备上，模型生成速度最高可达每秒 89  个 token。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8e072ec9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F7avdgR0YVzIx9mmk6jkxZUgb1RGgFDPBpJ8YyXEl81Er1WlYuhPB4zMA2v7Ziag0mUaLHMWVGmtvdKSjia2qLIcgbL4zKM5cqpOhqLae8wibLs%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

**在个人设备上，能做什么**

我们已在 RTX Spark 128 GB、DGX Spark 128 GB 、M5 Max Mac 128 GB、64 GB Mac mini，以及搭载 4090D 的设备上完成 Hy4 flash 的本地部署。

处理长材料时，读入和生成速度都很重要。例如，可以把两版方案放进同一轮对话，让模型找出改动，再追问哪些变化会影响下周上线；也可以在编辑器里选中刚修改的函数，让它起草测试用例。

在不同设备和测试条件下，我们得到以下结果：

* 48 GB 显存设备：在 10K 上下文测试中，平均每秒生成 89 个 token。
* M5 Max Mac：Q3\_K 版本在 32K 上下文测试中，每秒生成 47 个 token。
* RTX Spark 128 GB：SPARK-4Bit-Fast 版本在 16K 上下文测试中，每秒读入 717 个 token、生成 33 个 token。

**模型权重从约 410 GiB 缩至约 126 GiB**

Hy4 flash 的原始权重约为 410.27 GiB。为适配不同设备，我们开源了多个量化版本，包括通用的 Q4\_K\_M、在 M5 Max 上完成实测的 Q3\_K、体积更小的 IQ2-AH，以及面向 Spark 的两个 4-bit 版本。

其中，Q3\_K 的权重为 144.70 GiB，约为原始版本的 35%；IQ2-AH 的权重为 125.73 GiB，比原始版本减少约 285 GiB，存储占用降低约 69%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1c629114&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F7avdgR0YVzJwlEBHKHSkxrZYmUWLkVWDNVHNHfSOVxbTPqWAYOr52HZ4VyfGesP9wU34FoQBsfCBFlV1xP4tZAAfhKTrgiasEX0ETibDibUdeI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**测评：压缩后，模型多项任务表现与原模型差距不超过 0.4 分**

我们比较了量化前后模型在演示文稿生成、软件工程和自动化任务中的表现。在四项评测中，Q3\_K 与原模型的得分差距均不超过 0.4 分。例如，在 DeepSWE v1.1 中，得分从原模型的 64.6 分变为 64.3 分。

面向 Spark 的 SPARK-4Bit 在 PPTGenBench 中得到 54.1 分，与原模型相差 0.1分。这些评测结果表明，相应量化版本在所测任务中的得分与原模型接近。那么，压缩后模型在做 PPT、写代码这些日常任务上的的表现如何？

我们比较了量化前后模型在演示文稿生成、软件工程和自动化任务中的表现。在四项评测中，Q3\_K 与原模型的得分差距均不超过 0.4 分。例如，在 DeepSWE v1.1 中，得分从原模型的 64.6 分变为 64.3 分。面向 Spark 的 SPARK-4Bit 在 PPTGenBench 中得到 54.1 分，与原模型相差 0.1 分。

这些评测结果表明，量化版本模型在所测任务中的得分与原模型接近。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7fe691a0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F7avdgR0YVzJa91zew7tG3PQ2TcWJraO80vfBdwFqKMciaury3DgIDV5RI7GIWDYrn0stDLq8A06vQ878g3CcrwpReibiasg5wrrArOEQyMdD8E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**为不同内存设备优化运行方式**

压缩后的 Hy4 flash 仍有上百 GiB 的权重。为让它在不同个人设备上运行，AngelSlim 针对大内存设备和内存受限设备，分别优化了推理方式。

#### 1、大内存设备：提高生成速度

Hy4 flash是一个包含224B 参数量的模型。对于内存足以容纳完整计算权重的设备，可以通过 llama.cpp 运行压缩版本。我们为 llama.cpp 增加了 Hy4 flash 模型结构支持，并针对 M5 Max 和 Spark 做了优化。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c3616da3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F7avdgR0YVzJmaYicJI5OZqcHvLl6yn2o0BWBticN2ypgpJSIT8Q9PG3A7OjZRyou3p2M6nNSiaPZmA28zbiavORsjdyqKrXwmeZ8ianVkfXg0oia0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在 Apple Silicon 上，修复计算图复用问题、优化解码计算并合并常用运算后，单路生成速度从每秒 27 个 token 提升到 39 个；进一步使用 DFly2 推测解码后，达到每秒 47 个，整体约为优化前的 1.7 倍。

在 RTX Spark 128 GB 上，调整计算方式并优化权重预加载后，生成速度从每秒 13.8 个 token 提升到 28.8 个；叠加 DFly2 后，代码场景下的输出速度可达每秒 40 多个 token。

#### 2、内存受限设备：减少等待和数据搬运

即使 Engram 权重已按需从 SSD 读取，压缩后近百 G 的计算权重仍超出许多端侧设备的可用显存。为此，我们为端侧推理引擎 Strata 适配了 Hy4 flash，通过 offload 按需加载计算权重，降低部署门槛。我们还分别优化了 Prefill 和 Decode 的计算路径，减少权重搬运带来的开销。

在 Prefill 阶段，长输入会被切分为多个 chunk，对此我们沿用了Strata的按层推进计算顺序，加载一层权重后直接处理多个 chunk后再进入下一层，避免为每个 chunk 重复加载同一层权重。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2463bb0d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F7avdgR0YVzKkupMNB8DVEhQzibYPz43YcoZibqMf0icSnkxnJNaVK3zbHP4OteS4scEJOKAVGrxKicx8vsAkVj1lyRUcZzgkp4y9xG35kibzFwxc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

而到了 Decode 阶段，内存带宽成了更大的瓶颈。为了尽可能的减小权重搬运的数据量，我们在 Strata 上实现了计算动态分流，结合当前设备的运行速率、硬件等因素，针对 Cache miss 的场景，动态分流一定比例的专家在 CPU 上完成计算，最小化等待的时间。最后采用自研 DFly2 投机解码技术与 Strata 的专项适配大幅提高生成速度，将性能提升到极致。

通过这些压缩和运行优化，Hy4 flash 得以在个人电脑等算力有限的设备上运行，为本地处理工作材料提供了更多选择。

#### 附：模型下载地址

* GitHub：<https://github.com/Tencent/AngelSlim>
* Hugging Face：<https://huggingface.co/AngelSlim/Hy4-flash-GGUF>
* ModelScope：<https://www.modelscope.cn/models/AngelSlim/Hy4-flash-GGUF>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=c001b88d&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkwODU2OTQyNQ%3D%3D%26mid%3D2247499086%26idx%3D1%26sn%3D2621d76c5d058dc9b5b0236f602c4895)
