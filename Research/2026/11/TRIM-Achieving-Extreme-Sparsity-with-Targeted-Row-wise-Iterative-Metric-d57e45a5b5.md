---
title: "TRIM: Achieving Extreme Sparsity with Targeted Row-wise Iterative Metric-driven Pruning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.16743"
tags: ["TRIM", "行级稀疏", "LLM剪枝"]
---

# TRIM: Achieving Extreme Sparsity with Targeted Row-wise Iterative Metric-driven Pruning

提出TRIM按输出行分配稀疏率，80%稀疏下显著降低Qwen2.5-14B与OPT-13B的困惑度。

[阅读原文](https://arxiv.org/abs/2505.16743)

## 内容

arXiv:2505.16743v3 Announce Type: replace-cross
Abstract: Large language models (LLMs) present substantial computational and memory challenges. Existing one-shot pruning methods often use a uniform sparsity target for all rows within a layer, which can be too coarse at high sparsity. This work introduces TRIM (Targeted Row-wise Iterative Metric-driven pruning), a forward-statistics-based wrapper that allocates different sparsity ratios to individual output rows while keeping model weights frozen. TRIM separates the choice of which weights to prune (scoring) from how many to prune in each row (allocation), and composes with existing scorers and layer-wise allocations. Across Qwen2.5, LLaMA-2, and OPT models, its largest gains occur at 70-80% sparsity. At 80%, adding TRIM to OWL reduces WikiText-2 perplexity from 348.48 to 180.67 for Qwen2.5-14B and from 6461.43 to 324.14 for OPT-13B. We conclude that fine-grained, row-wise allocation is an effective mechanism for substantially improving one-shot pruning quality in the extreme-sparsity regime. Code: https://github.com/flobk/TRIM.
