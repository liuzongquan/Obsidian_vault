---
title: "ResKV: Reconstructing Omitted Attention Contributions for Fixed-Budget KV Cache Compression"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.29591"
tags: ["ResKV", "KV缓存压缩", "长上下文"]
---

# ResKV: Reconstructing Omitted Attention Contributions for Fixed-Budget KV Cache Compression

提出ResKV将固定KV预算分为精确主缓存与残差缓存，重建被淘汰token在softmax分子分母上的贡献，在LongBench与RULER上同预算下普遍提升。

[阅读原文](https://arxiv.org/abs/2607.29591)

## 内容

arXiv:2607.29591v2 Announce Type: replace
Abstract: KV cache compression is essential for efficient long-context inference. Existing eviction methods permanently discard unselected tokens and consequently remove their aggregate contribution to attention. Merging-based alternatives preserve more information but can perturb retained keys and values that should remain exact. We observe that the information omitted by cache eviction can be formulated as residual statistics in both the numerator and denominator of softmax attention. Based on this observation, we propose ResKV, which divides a fixed KV budget into an exact main cache and a compact residual cache that reconstructs the contribution of omitted tokens. ResKV lets main-cache tokens and residual entries participate in the same softmax normalization, so residual entries restore both attention numerator and denominator mass rather than acting as a post-hoc correction. A construction-time validation proxy determines residual allocation for each layer and KV head, while a decode-time dynamic gate adjusts residual contributions for individual queries. Comprehensive evaluations on LongBench and RULER, covering query-aware and query-agnostic settings, multiple backbones, cache budgets, and representative compression baselines, demonstrate broad improvements under the same retained KV budget while preserving the practical efficiency of compressed decoding, including peak memory usage and long-context decode throughput.
