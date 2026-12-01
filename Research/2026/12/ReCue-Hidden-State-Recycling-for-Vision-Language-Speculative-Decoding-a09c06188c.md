---
title: "ReCue: Hidden-State Recycling for Vision-Language Speculative Decoding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40301"
tags: ["ReCue", "视觉投机解码", "2.68-3.05x"]
---

# ReCue: Hidden-State Recycling for Vision-Language Speculative Decoding

提出ReCue，回收视觉条件隐藏状态构建投机解码草稿树，图像解码加速2.68-3.05倍。

[阅读原文](https://arxiv.org/abs/2611.40301)

## 内容

arXiv:2611.40301v1 Announce Type: new
Abstract: Autoregressive decoding remains a bottleneck for vision-language models. Speculative decoding reduces this cost through parallel verification, but text-matched reuse can preserve successor rankings that are incompatible with the current visual input. We introduce ReCue, which brings the target model's visual awareness into cache-based draft-tree construction by recycling visually conditioned hidden states. A residual predictor or a same-root historical transition estimates the state after the draft root. The frozen target language head reranks a compact pool of current and retrieved candidates in this state, guiding continuation retrieval and tree expansion under a fixed node budget. Across three vision-language models, ReCue achieves pooled decode speedups of 2.68-3.05x on images and 2.37-2.57x on video over autoregressive decoding, with gains also demonstrated in SGLang. Code: https://github.com/whucs21Mzy/ReCue.
