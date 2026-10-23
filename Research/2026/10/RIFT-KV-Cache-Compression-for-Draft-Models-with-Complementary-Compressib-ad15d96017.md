---
title: "RIFT: KV Cache Compression for Draft Models with Complementary Compressibility Training"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31098"
tags: ["RIFT", "KV缓存压缩", "推测解码"]
---

# RIFT: KV Cache Compression for Draft Models with Complementary Compressibility Training

提出面向草稿模型的选择式KV缓存压缩与可压缩性训练，8K缓存下Qwen3.5-4B保留超98%接受长度。

[阅读原文](https://arxiv.org/abs/2610.31098)

## 内容

arXiv:2610.31098v1 Announce Type: new
Abstract: Speculative decoding is a popular decode acceleration method. As such, it is particularly relevant to long-output generation, which requires an increasingly large KV cache. KV cache compression offers a way to constrain costs in long-context drafting. However, compression methods that focus on prefill information can lose relevance as the output length grows. We term this phenomenon decode staleness and show that it degrades draft model accuracy under selection-based KV cache compression. We introduce RIFT, a family of selection-based KV cache compression strategies that balance prefill information and recent generated tokens. We show that refreshing the KV cache selection during token generation significantly improves the drafter's quality at the cost of additional decode latency. To alleviate the refresh costs, we propose an adaptive KV refresh strategy that reduces the number of score calculations while retaining the drafter's quality. We further demonstrate how a compressibility-driven drafter training phase, based on sparse attention masks, can improve the drafter's quality under a compressed KV cache. Combined with compressibility training, RIFT enables Qwen3.5-4B, drafting for Qwen3.5-122B, to retain over 98% of its full-cache acceptance length on 32K-token inputs, 4K-token outputs, and an 8K-token KV cache budget.
