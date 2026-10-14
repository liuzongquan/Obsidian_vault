---
title: "Kwai Summary Attention V2 Technical Report"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18654"
tags: ["KSA V2", "摘要注意力", "KV缓存压缩"]
---

# Kwai Summary Attention V2 Technical Report

快手发布Summary Attention V2技术报告，让summary token同时承担KV记忆与稀疏索引两种角色，实现更灵活的KV缓存压缩并降低全注意力层计算。

[阅读原文](https://arxiv.org/abs/2610.18654)

## 内容

arXiv:2610.18654v1 Announce Type: cross
Abstract: Summary-token architectures such as Kwai Summary Attention (KSA) compress distant context into learnable Summary token per chunk, and hybrid variants interleave these layers with full attention to retain exact access to the original text. In such hybrid KSA-Full architecture, the interleaving inserted summary tokens are served as a streaming flow role across different layers. Although effective, however, it also introduce some bottlenecks: (1) the different layers summary compression chunk must be same, therefore hard to reach a flexible KV Cache compression, e.g., different layer set different summary compression chunk window. (2) in the full-attention layers, the summary token introduced additional computation cost, but such layer ignore them and still pay quadratic prefilling, therefore unfriendly to the computation side. Motivated by them, we developed the KSA V2, which not only achieves a more flexible KV cache memory compression but also reduces the computation cost in Full attention layer. Specifically, we found that the summary tokens can serve two roles: the KV memory and sparse indexer.
