---
title: "GSM: Efficient Language Modeling with Shared Global State"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.33465"
tags: ["GSM", "共享全局状态", "高效语言模型"]
---

# GSM: Efficient Language Modeling with Shared Global State

提出共享全局状态GSM编码器-解码器架构，固定窗口状态降低KV缓存与注意力开销。

[阅读原文](https://arxiv.org/abs/2609.33465)

## 内容

arXiv:2609.33465v2 Announce Type: replace
Abstract: Efficient language models must reduce not only the cost of individual accesses to past context but also the overhead of repeatedly selecting and processing historical information across layers. We introduce the Global State Model (GSM), a causal encoder--decoder architecture that concentrates the selection and aggregation of long-range information in the encoding stage. Through multiple stages of history retrieval, the encoder progressively incorporates long-range information into representations at recent positions, forming a shared state with a fixed window size. Each decoder layer accesses this same state using queries updated from the preceding layer, preserving computational depth while avoiding repeated construction of historical key--value (KV) representations and long-range indexing. As a result, neither the decoder's per-step attention cost nor its KV cache size grows with the history length. Experiments show that GSM improves computational efficiency and reduces cache overhead while maintaining model performance and the ability to use long-range information, offering a shared-state architecture for efficient language modeling.
