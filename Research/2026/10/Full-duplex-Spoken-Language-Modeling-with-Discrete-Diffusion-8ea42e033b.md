---
title: "Full-duplex Spoken Language Modeling with Discrete Diffusion"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17780"
tags: ["Diffuplex", "全双工语音", "离散扩散"]
---

# Full-duplex Spoken Language Modeling with Discrete Diffusion

提出Diffuplex全双工语音语言模型，基于离散扩散实现13.0令牌/前向，平衡智能与响应效率。

[阅读原文](https://arxiv.org/abs/2610.17780)

## 内容

arXiv:2610.17780v1 Announce Type: new
Abstract: We introduce Diffuplex, a full-duplex spoken language model based on discrete diffusion that achieves an unprecedented balance between linguistic intelligence and response efficiency. With thinking mode, Diffuplex delivers 13.0 tokens per forward pass, reaching an average of 1872 tokens per second and substantially surpassing the frontier autoregressive (AR) models in decoding speed. Without thinking, Diffuplex matches the first-audio latency of existing full-duplex models while achieving markedly stronger linguistic intelligence. This capability is enabled by separating when to say from what to say at the training level, rather than compressing both into a single autoregressive timeline. During inference, Diffuplex continuously tracks the user speech through an AR interaction policy, while independently generating and refining response content through parallel diffusion. Consequently, semantic computation is no longer bounded by the perception audio frame rate, allowing intelligence and responsiveness to improve simultaneously. Taken together, these results establish a new paradigm for spoken agents that can sustain real-time dialogue while devoting parallel computation to intelligent response generation. Training code and checkpoints will be avaliable soon.
