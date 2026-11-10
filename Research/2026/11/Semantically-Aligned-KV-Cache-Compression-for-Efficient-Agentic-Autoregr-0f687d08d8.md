---
title: "Semantically Aligned KV Cache Compression for Efficient Agentic Autoregressive Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11452"
tags: ["SemanticKV", "KV缓存压缩", "视频生成"]
---

# Semantically Aligned KV Cache Compression for Efficient Agentic Autoregressive Video Generation

提出语义对齐的免训练KV缓存压缩，在智能体自回归视频生成中提速1.22倍并降内存3.35倍。

[阅读原文](https://arxiv.org/abs/2611.11452)

## 内容

arXiv:2611.11452v1 Announce Type: new
Abstract: Agentic autoregressive video generation combines semantic planning, sequential generation, and visual verification for controllable synthesis. Growing visual histories enlarge the key-value (KV) cache, increasing memory use and attention costs across candidate rollouts. Existing compression methods primarily optimize individual generators without the planner's semantic constraints, risking low priority for states supporting requested attributes or actions. We introduce SemanticKV, a training-free method for semantically aligned KV cache compression. To our knowledge, SemanticKV is the first KV cache compression method for agentic autoregressive video generation that explicitly uses planner-extracted semantic constraints to guide retention. Text cross-attention identifies constraint-related video positions, whose self-attention queries are collected into separate groups. Attention weights are averaged within each group and maximized across groups, giving each cached entry a high score when strongly used by any represented constraint. A single top-k selection retains high-scoring entries under the memory budget, leaving their keys, values, and positions unchanged. For fixed query groups and equal entry costs, this selection minimizes an additive upper bound on worst-group discarded attention. The method operates independently within each candidate without retraining or additional video generations. We evaluate four AR video backbones on three benchmarks for 5-, 30-, and 60-second generation. On Causal Forcing at a compression ratio of 0.7, SemanticKV obtains a VBench Total Score of 84.10, compared with 84.05 for the strongest compressed baseline and 83.99 for Full KV. It achieves a 1.22x speedup over Full KV and reduces KV-cache memory from 6.04 GB to 1.81 GB, a 3.35x reduction.
