---
title: "MiniMax M3.1 Flash开源，上线72小时处理Token超过100万亿"
source: "MiniMax 稀宇科技"
category: "综合"
score: 90
published: "2026-10-23T08:56:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzE5MTA3NzcxMQ==&mid=2247489204&idx=1&sn=bc21e172929a366edfe02c720bef9208"
tags: ["MiniMax M3.1 Flash", "428B参数", "全模型稀疏注意力"]
---

# MiniMax M3.1 Flash开源，上线72小时处理Token超过100万亿

MiniMax 官方开源 M3.1 Flash，总参 428B、激活 23B，采用全模型稀疏注意力、QAT 与功耗感知调度，上线 72 小时处理超 100 万亿 Token。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzE5MTA3NzcxMQ==&mid=2247489204&idx=1&sn=bc21e172929a366edfe02c720bef9208)

## 内容

原创 MiniMax 2026-10-23 08:56 上海

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f3670ed5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUqLjwjsK1PfWxn0Aeu8jeSK8x9Me9s5icibHtEjibbqcuY9Daawj7TfejpoyE1cIqAWc6WY2Gj1nWsSPZV5hKFcI1zBuKPoyuDbTyiaKia9O6hw0%2F0%3Fwx_fmt%3Djpeg)

今天，我们开源 MiniMax M3.1 Flash 的模型权重，总参数 428B，激活参数 23B。

相较于上一代 M3 模型，M3.1 Flash 的模型能力实现了全面提升。此外，通过全模型稀疏注意力、量化感知训练和 Power-aware scheduling 等优化工作，M3.1 Flash 进一步提升了推理效率：

* **全模型稀疏注意力：**前三个全注意力层替换为稀疏注意力；
* **QAT****：**路由 MoE 专家迁移到 W4A4（共享专家除外），稀疏注意力索引器和主分支从 Q8KV8 迁移到 Q8KV4；
* **Power****-****aware scheduling****：**通过对计算卡功耗的精细分配，保持计算卡持续维持算力高位，极致压榨硬件效率。

感谢全球开发者的支持和喜爱。M3.1 Flash 上线后，72 小时内真实用户处理超过 100 万亿 Token。

我们携手华为昇腾、平头哥、昆仑芯、摩尔线程、壁仞、海光、沐曦、天数、NVIDIA、AMD 等海内外芯片厂商，以及 Together AI、Fireworks、Nebius、Baseten、Modal、DigitalOcean 等推理和云服务平台，共同推进 M3.1 Flash 的开源首日接入。

此外，vLLM、SGLang、智源 FlagOS 和 Hugging Face、魔搭等推理框架与开源社区，也将与 MiniMax 一齐推动模型在不同芯片、云平台和开发环境中的应用，持续拓展全球 AI 开源生态。

开源地址：

Hugging Face：<https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash>

魔搭社区：<https://modelscope.cn/models/MiniMax/MiniMax-M3.1-Flash>

Intelligence with Everyone.

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=609aa7d7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FUqLjwjsK1PeN4vYU9QCRgFBeMTsmZBNxBHzmqyS5rj95u8zalOGXtqDVjkHnic9E6FIeqTVicLZyXbuYsSyoRLAept22ib7LqKpZM1By8ibCHkI%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=38d9d730&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzE5MTA3NzcxMQ%3D%3D%26mid%3D2247489204%26idx%3D1%26sn%3Dbc21e172929a366edfe02c720bef9208)
