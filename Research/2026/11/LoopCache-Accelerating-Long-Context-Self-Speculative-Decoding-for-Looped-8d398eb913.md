---
title: "LoopCache: Accelerating Long-Context Self-Speculative Decoding for Looped Transformers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24301"
tags: ["LoopCache", "循环模型", "自投机解码"]
---

# LoopCache: Accelerating Long-Context Self-Speculative Decoding for Looped Transformers

LoopCache用置信引导动态草稿与循环KV缓存轮转，长上下文循环Transformer解码较WFD/LoopSpec平均加速10.25/14.56倍。

[阅读原文](https://arxiv.org/abs/2611.24301)

## 内容

arXiv:2611.24301v1 Announce Type: new
Abstract: Looped Transformers achieve large effective depth with compact models by repeatedly applying a weight-shared block across R recurrent steps, each maintaining a loop-specific key-value (KV) cache. To accelerate sequential loop execution, recent wave-style self-speculative methods like WaveFront Decoding (WFD) and LoopSpec pipeline draft and target tokens across loops in a single step. However, they face two critical limitations. First, they draft only at fixed loops and ignore intermediate prediction changes, wasting computation on stale trajectories. Second, batching tokens from different loops loads up to Rx the KV cache per step, severely amplifying memory traffic in long-context scenarios. To address these challenges, we propose LoopCache, an efficient self-speculative decoding framework for long-context Looped Transformers. Based on the correlation between prediction switches and output confidence, LoopCache introduces confidence-guided dynamic draft updating to refine drafts in flight across all intermediate loops. Furthermore, LoopCache employs a cyclic loop KV cache strategy that rotates through loop-specific KV caches, restricting per-step KV traffic to a single loop while batching tokens at the nearest matching cycle for lossless verification. By also selectively retaining independent KV caches for a few loop-sensitive shallow layers, LoopCache improves acceptance rates with negligible overhead. Experiments show that LoopCache achieves average 10.25x and 14.56x speedup over WFD and LoopSpec.
