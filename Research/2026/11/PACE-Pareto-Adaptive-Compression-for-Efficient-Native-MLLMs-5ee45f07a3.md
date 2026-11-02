---
title: "PACE: Pareto-Adaptive Compression for Efficient Native MLLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.24005"
tags: ["PACE", "视觉Token", "原生MLLM"]
---

# PACE: Pareto-Adaptive Compression for Efficient Native MLLMs

提出PACE原生MLLM视觉token压缩，按高宽方向估计显著性并做Pareto预算分配，25%-50%保留率近无损。

[阅读原文](https://arxiv.org/abs/2610.24005)

## 内容

arXiv:2610.24005v3 Announce Type: replace-cross
Abstract: Native multimodal large language models (native MLLMs) jointly encode visual and linguistic sequences within a unified autoregressive Transformer, emerging as a promising paradigm for multimodal understanding. Unlike conventional ViT-based MLLMs relying on external vision encoders, ViT-free native MLLMs tokenize pixel patches directly, potentially suffering severe visual token redundancy. A pilot study confirms this: unlike ViT-based models that degrade under compression, ViT-free MLLMs tolerate aggressive compression with near-lossless or even improved performance. Yet existing compression methods target ViT-based settings, leaving native MLLMs, which stand to gain the most, unexplored. To close this gap, we introduce an analysis pipeline centered on token discriminability and cross-dimensional heterogeneous redundancy, revealing that (i) redundancy is distributed independently and heterogeneously along height and width axes, and (ii) early-layer visual tokens are indiscriminable and uniformly redundant. Guided by these findings, we propose PACE (Pareto-Adaptive Compression for Efficient Native MLLMs), the first visual token compression framework tailored for native MLLMs with Multimodal-RoPE. Leveraging dimensional decoupling of positional encoding, PACE decomposes attention into two orthogonal spatial saliency estimates along height and width, gated by a positional attention signal, yielding direction-aware importance with negligible overhead. It further casts token budget allocation as Pareto optimization over performance preservation, inference efficiency, and spatial coverage, jointly identifying optimal compression depths and retention ratios. Experiments show PACE maintains near-lossless performance at only 25%-50% visual token retention, even improving several benchmarks, while delivering over 2x FLOPs reduction.
