---
title: "Memory-Efficient Speculative Decoding with Quantized Draft KV Cache"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20565"
tags: ["投机解码", "草稿KV量化", "内存降66%"]
---

# Memory-Efficient Speculative Decoding with Quantized Draft KV Cache

量化草稿模型KV缓存，草稿缓存内存降66.20%，两缓存合计降23.95%，接受率仅降1.36%。

[阅读原文](https://arxiv.org/abs/2611.20565)

## 内容

arXiv:2611.20565v1 Announce Type: cross
Abstract: Speculative decoding reduces generation cost, but it stores two KV caches: one for the target model and one for the draft model. We reduce this extra memory by quantizing the draft cache. The target cache and verifier remain in BF16, so that compression cannot change the target model's final correction rule. We first study how to divide precision between keys and values. A naive per-token quantizer makes keys appear much more sensitive: splitting a 12-bit budget, K8V4 beats K4V8 in acceptance by 10.87pp. However, with grouped per-channel keys, the gap becomes -0.25pp. A controlled Qwen test confirms that changing only the key quantizer can erase or reverse the preferred bit split. Hence, following KIVI, we propose K4V4 quantization with per-channel keys and per-token values. Across six model pairs, our method reduces draft cache memory by 66.20%, and combined memory across both caches by 23.95%. Mean acceptance drops from 57.93% to 57.14%, only 1.36% relative. Overall, quantized draft caches can make speculative decoding more memory efficient; as a predictive principle for efficient AI design, key and value precision must be co-designed with the quantizer layout.
