---
title: "SPARE: State-Aware Recurrent Memory Compression for Efficient Hybrid Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.07552"
tags: ["SPARE", "循环状态压缩", "解码加速"]
---

# SPARE: State-Aware Recurrent Memory Compression for Efficient Hybrid Language Models

提出免训练SPARE框架，用主成分分析把循环状态压到低维子空间，4倍压缩与2倍解码吞吐。

[阅读原文](https://arxiv.org/abs/2611.07552)

## 内容

arXiv:2611.07552v2 Announce Type: replace
Abstract: Modern hybrid language models increasingly incorporate recurrent architectures, including gated linear attention and selective state-space models, to improve inference efficiency. While these architectures summarize historical information in fixed-size states, recurrent memory often exhibits substantial low-rank redundancy, offering opportunities for further compression. To exploit this redundancy, we introduce SPARE (State Projection for Accelerated Recurrent Execution), a training-free framework that compresses recurrent memory into fixed low-dimensional subspaces. SPARE constructs these subspaces through principal component analysis of recurrent-state statistics and supports rank allocation across layers and heads. Crucially, SPARE maintains and updates recurrent states directly in the compact space, enabling efficient recurrent reads and writes without online decomposition or dense-state reconstruction. This design reduces both recurrent-state memory traffic and per-request storage, improving decoding efficiency and supporting higher inference concurrency. Across two hybrid language models, OLMo Hybrid 7B and Granite 4.0 H-Small, SPARE achieves 4-fold recurrent-state compression and up to 2.00x peak full-model decoding throughput, while preserving or improving six-task average retrieval accuracy with its quality-oriented configuration.
