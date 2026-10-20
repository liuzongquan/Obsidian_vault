---
title: "SLA2: Sparse-Linear Attention with Learnable Routing and Quantization-aware Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.12675"
tags: ["SLA2", "稀疏线性注意力", "视频扩散"]
---

# SLA2: Sparse-Linear Attention with Learnable Routing and Quantization-aware Training

提出SLA2，用可学习路由和量化感知训练改进稀疏线性注意力，视频扩散获18.6倍加速。

[阅读原文](https://arxiv.org/abs/2602.12675)

## 内容

arXiv:2602.12675v2 Announce Type: replace-cross
Abstract: Sparse-Linear Attention (SLA) combines sparse and linear attention to accelerate diffusion models and has shown strong performance in video generation. However, (i) SLA relies on a heuristic split that assigns computations to the sparse or linear branch based on attention-weight magnitude, which can be suboptimal. Additionally, (ii) after formally analyzing the attention error in SLA, we identify a mismatch between SLA and a direct decomposition into sparse and linear attention. We propose SLA2, which introduces (I) a learnable router that dynamically selects whether each attention computation should use sparse or linear attention, (II) a more faithful and direct sparse-linear attention formulation that uses a learnable ratio to combine the sparse and linear attention branches, and (III) a sparse + low-bit attention design, where low-bit attention is introduced via quantization-aware fine-tuning to reduce quantization error. Experiments show that on video diffusion models, SLA2 can achieve 97% attention sparsity and deliver an 18.6x attention speedup while preserving generation quality.
