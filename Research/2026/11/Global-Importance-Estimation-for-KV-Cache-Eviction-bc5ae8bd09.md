---
title: "Global Importance Estimation for KV Cache Eviction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24969"
tags: ["PRKV", "KV缓存", "PageRank"]
---

# Global Importance Estimation for KV Cache Eviction

提出PRKV无训练KV缓存淘汰方法，用个性化PageRank估计多跳全局token重要性，在90%压缩下保持性能。

[阅读原文](https://arxiv.org/abs/2611.24969)

## 内容

arXiv:2611.24969v1 Announce Type: cross
Abstract: Memory consumption of the key-value (KV) cache remains a central bottleneck for long-context LLM inference. We introduce PRKV, a training-free KV eviction method that estimates multi-hop global token importance by applying Personalized PageRank over attention-induced transition graphs. This enables importance propagation beyond recency or instantaneous attention, without modifying the model. We benchmark PRKV on long-context understanding, sparse retrieval, and chain-of-thought reasoning tasks using multiple LLM families. Under moderate to aggressive compression ratios, including up to 90%, PRKV achieves competitive task performance against established eviction baselines while reducing peak memory usage with low end-to-end overhead. These results demonstrate that multi-hop global influence estimation yields a favorable accuracy--memory trade-off for scalable long-context inference.
