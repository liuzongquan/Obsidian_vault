---
title: "GSM: Efficient Language Modeling with Shared Global State"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.33465"
tags: ["GSM", "共享全局状态", "高效语言模型"]
---

# GSM: Efficient Language Modeling with Shared Global State

提出Global State Model，将历史获取与深度计算分离，缓存成本不随历史增长，性能可比DeepSeek-V4.1-Flash基线。

[阅读原文](https://arxiv.org/abs/2609.33465)

## 内容

arXiv:2609.33465v3 Announce Type: replace
Abstract: Improving language model efficiency requires not only cheaper operations but also eliminating redundant computation. We argue that effective modeling requires information accessibility and computational depth, but not repeated historical retrieval across layers. Guided by this principle, we introduce the Global State Model (GSM), a causal encoder--decoder architecture that separates historical information acquisition from deep computation. The encoder progressively aggregates long-range information through multi-stage sparse retrieval into a fixed-size shared state, while decoder layers perform successive transformations over this state without repeated historical access. This design makes decoder attention and cache costs independent of history length, while dependency-aware pruning further reduces prefill computation. Experiments across multiple model scales show that GSM achieves downstream performance comparable to matched DeepSeek-V4.1-Flash-based baselines, with improvements at some scales, while preserving long-context retrieval capabilities. GSM also improves training and inference throughput and reduces cache overhead. These results demonstrate that eliminating architectural redundancy offers an effective path toward efficient language modeling without sacrificing information accessibility or computational depth.
