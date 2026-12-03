---
title: "MAB-Sparse: Accelerating MLLM Prefill via Modality-Aware Balanced N:M Activation Sparsity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03406"
tags: ["MAB-Sparse", "激活稀疏", "MLLM加速"]
---

# MAB-Sparse: Accelerating MLLM Prefill via Modality-Aware Balanced N:M Activation Sparsity

MAB-Sparse按模态重排通道并做平衡分组实现N:M激活稀疏，解码预填充最高加速1.62倍。

[阅读原文](https://arxiv.org/abs/2612.03406)

## 内容

arXiv:2612.03406v1 Announce Type: new
Abstract: Multimodal large language models (MLLMs) process many visual and text tokens during prefill, making decoder linear layers a major inference bottleneck. N:M activation sparsity can reduce this cost, but existing methods overlook multimodal activation characteristics. Our work presents the first systematic study of N:M activation sparsity for MLLM prefill and identifies two key challenges: visual and text tokens rely on different important channels, and important channels compete for a fixed retention budget within local groups. To this end, we propose MAB-Sparse, a Modality-Aware Balanced N:M Activation Sparsity framework. First, Modality-aware Channel Reordering (MCR) combines modality-specific activation statistics with weight sensitivity to distribute important channels across local groups at three activation sites. Second, Head-aware Balanced Grouping (HBG) exploits head-level importance to construct stratified cross-head groups at shared within-head dimensions. Third, a fused CUDA packing kernel performs mapped reads, dynamic Top-$N$ selection, and sparse packing for direct sparse-GEMM execution. Experiments on four MLLMs and nine multimodal benchmarks show that MAB-Sparse better preserves performance than existing methods under 2:4, 4:8, and 8:16 sparsity, while achieving up to $1.62\times$ decoder-prefill speedup.
