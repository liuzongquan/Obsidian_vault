---
title: "Simpler and Stronger Baselines for All-in-One Image Restoration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2512.10581"
tags: ["SymUNet", "图像复原", "结构对称"]
---

# Simpler and Stronger Baselines for All-in-One Image Restoration

提出极简基线SymUNet，用结构对称归纳偏置实现高效全能图像复原。

[阅读原文](https://arxiv.org/abs/2512.10581)

## 内容

arXiv:2512.10581v2 Announce Type: replace
Abstract: Current methods for all-in-one image restoration increasingly rely on complex mechanisms, such as Mixture-of-Experts or prompt learning, to handle diverse degradations.In this work, we challenge this trend by showing that structural symmetry provides a strong and effective inductive bias, which is often sufficient to support high-quality restoration in many practical settings. We propose SymUNet, a minimalist baseline that enforces strict encoder-decoder alignment via simple additive fusion, which outperforms complex state-of-the-art models on standard benchmarks while significantly reducing computational costs. Furthermore, to address the negative transfer observed in highly diverse degradation scenarios (e.g., 5-task settings), we introduce SE-SymUNet, which leverages frozen semantic priors (CLIP) to disentangle conflicting restoration tasks. Extensive experiments demonstrate that our approach establishes a simpler, stronger, and more efficient foundation for multi-degradation learning.
