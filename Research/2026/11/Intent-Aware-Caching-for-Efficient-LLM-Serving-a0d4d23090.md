---
title: "Intent-Aware Caching for Efficient LLM Serving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09715"
tags: ["IAC", "前缀缓存", "LLM服务"]
---

# Intent-Aware Caching for Efficient LLM Serving

提出意图感知缓存淘汰策略IAC，在真实负载上达到34.6%缓存命中率，平均服务延迟最高降低46.1%。

[阅读原文](https://arxiv.org/abs/2611.09715)

## 内容

arXiv:2611.09715v1 Announce Type: new
Abstract: Modern LLM serving systems use prefix caching to accelerate multi-turn conversational workloads. They cache the key-value states of previous conversation prefixes and reuse them when subsequent requests share the same prefix, to avoid redundant prefill computation and reduce serving latency. However, achieving a high cache hit rate remains challenging because cache reuse depends on whether a conversation continues and how soon the next turn arrives. Our analysis of real workloads shows that user intent is a useful signal for this behavior, as different intents exhibit different continuation probabilities and inter-turn delays. Based on this key insight, we propose Intent-Aware Caching (IAC), an online eviction policy that classifies requests by intent, learns lightweight reuse statistics from recent serving logs and leverages these statistics to guide an oracle-inspired eviction strategy. Extensive evaluation on real workloads (WildChat and ShareChat) shows that IAC reaches a 34.6% cache hit rate. This substantially outperforms both the previous learning-based approach (18.8%) and traditional methods such as least recently used (LRU, 12.2%), while reducing average serving latency by up to 46.1%.
