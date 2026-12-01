---
title: "A Shared Future-Attention Direction in Key Space for KV Cache Eviction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40486"
tags: ["FAS-KV", "KV缓存淘汰", "长上下文"]
---

# A Shared Future-Attention Direction in Key Space for KV Cache Eviction

发现累积未来注意力可由键空间中单一共享方向近似，提出FAS-KV仅用单次投影打分，淘汰方法中表现最佳。

[阅读原文](https://arxiv.org/abs/2611.40486)

## 内容

arXiv:2611.40486v1 Announce Type: new
Abstract: Long-context inference is increasingly constrained by the memory and computation of the key-value (KV) cache. We show that cumulative future attention can be accurately approximated by a single linear direction in key space. After correcting for RoPE-induced rotations, this direction exhibits a dominant component shared across inputs within each model, layer, and KV head. Based on this finding, we propose FAS-KV, which learns a shared future-attention direction offline and scores cached tokens using a single key-space projection at runtime. At inference time, the method requires neither future queries nor access to attention matrices, making it lightweight and compatible with FlashAttention. Across LongBench, RULER, and Needle-in-a-Haystack, FAS-KV achieves the best or near-best performance among eviction methods, while maintaining low scoring overhead.
