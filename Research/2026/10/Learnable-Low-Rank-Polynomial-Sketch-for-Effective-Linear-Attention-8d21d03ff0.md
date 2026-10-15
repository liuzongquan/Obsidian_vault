---
title: "Learnable Low-Rank Polynomial Sketch for Effective Linear Attention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14219"
tags: ["LLoPS", "线性注意力", "多项式核"]
---

# Learnable Low-Rank Polynomial Sketch for Effective Linear Attention

提出可学习低秩多项式草图LLoPS，证明其近似误差严格小于既有线性注意力方法，在大量基准上取得最高性能，缓解高维多项式核不可精确计算的问题。

[阅读原文](https://arxiv.org/abs/2610.14219)

## 内容

arXiv:2610.14219v1 Announce Type: cross
Abstract: Softmax attention in Transformers suffers from quadratic complexity in sequence length, making it impractical for long-context applications. Linear attention alleviates this issue by replacing the exponential kernel with alternative functions that enable linear-time computation. Among existing linear attention approaches, recent studies have shown that polynomial kernels are particularly effective, as they exhibit sparse and spiky behavior similar to softmax attention, which emphasizes large dot products while suppressing irrelevant interactions. However, the exact computation of high-degree polynomial kernels is infeasible for high-dimensional representations. As a result, prior work relies on approximate polynomial kernels. This introduces a non-negligible approximation error. In this paper, we show that, from the perspective of polynomial kernel approximation, existing linear attention methods are still suboptimal. We propose \textbf{L}earnable \textbf{Lo}w-Rank \textbf{P}olynomial \textbf{S}ketch (LLoPS), a principled and flexible framework for approximating polynomial kernels with linear attention. Our method learns a low-rank polynomial sketch that provably achieves a strictly smaller approximation error than existing approaches. Experiment results show that LLoPS achieves the highest performance across extensive benchmarks, comparing with various linear attention baselines.
