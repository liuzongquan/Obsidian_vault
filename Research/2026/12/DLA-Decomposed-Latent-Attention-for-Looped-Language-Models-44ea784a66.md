---
title: "DLA: Decomposed Latent Attention for Looped Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02990"
tags: ["DLA", "KV缓存", "循环模型"]
---

# DLA: Decomposed Latent Attention for Looped Language Models

提出分解潜注意力DLA压缩多轮循环KV状态，驻留内存较LLA降低23.5%且任务分数平均提升2.29。

[阅读原文](https://arxiv.org/abs/2612.02990)

## 内容

arXiv:2612.02990v1 Announce Type: new
Abstract: Looped language models increase test-time computation by repeatedly applying shared Transformer layers, but storing key-value (KV) states from multiple loops introduces substantial inference memory overhead. We introduce Decomposed Latent Attention (DLA), which stores the full-dimensional mean across loops and compresses the remaining variation into low-dimensional contrast codes. Each loop reconstructs its historical KV states on demand. To address the discrepancy between parallel training and token-sequential inference, we further introduce DLA-SW, a sliding-window variant that retains exact KV states for recent tokens and completed compressed codes for distant history. When the training block fits within the window, block-parallel training preserves the cache dependencies of tokenwise decoding on the same prefix. DLA and DLA-SW are trained with the task loss only, without additional reconstruction supervision. We evaluate DLA and DLA-SW on Ouro-1.4B-Thinking and Huginn-3.5B across MATH-500, MBPP+, and QASPER using fixed cache hyperparameters. Averaged over these six settings, DLA reduces resident memory by 23.5% relative to LLA, while DLA-SW reduces by 15.2% relative to HLA. Across all twelve paired comparisons, the DLA variants improve task scores by 2.29 points on average.
