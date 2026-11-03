---
title: "AttentionIndex: Accelerating Learned Sparse Attention with a Causal Inverted-File Index"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02508"
tags: ["AttentionIndex", "稀疏注意力", "倒排索引"]
---

# AttentionIndex: Accelerating Learned Sparse Attention with a Causal Inverted-File Index

提出AttentionIndex，用因果倒排文件索引加速学习稀疏注意力，在百万token上下文提升预填充吞吐并恢复更多top-k召回。

[阅读原文](https://arxiv.org/abs/2611.02508)

## 内容

arXiv:2611.02508v1 Announce Type: new
Abstract: Learned sparse attention, used in production models such as DeepSeek-V4 and GLM-5, lets each query attend to only k keys chosen by a lightweight indexer, but the indexer still scores every key in the prefix. At one million tokens, this selection takes more than half of prefill time. Two-stage selection over contiguous blocks, as in HiSA, reduces this cost, but its recall declines as context grows at a fixed candidate budget. We present AttentionIndex, which routes each query over an inverted-file index that groups indexer keys by similarity and refines the candidates with the native indexer score. AttentionIndex builds the index during prefill, making new keys searchable immediately, reusing previous clustering to keep maintenance cheap, and exposing each query only to clusters built from its own prefix. On GLM-5.3 and DeepSeek-V4-Flash at one million tokens, AttentionIndex delivers 1.3-1.8 times the prefill throughput of exhaustive selection, and at throughput within 5% of HiSA, it recovers 17.0 and 10.0 percentage points more of the exhaustive top-k, respectively. AttentionIndex also improves accuracy on long-context benchmarks by up to 18.4 percentage points over HiSA at the same candidate budget.
