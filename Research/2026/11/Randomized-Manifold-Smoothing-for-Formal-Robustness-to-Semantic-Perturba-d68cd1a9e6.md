---
title: "Randomized Manifold Smoothing for Formal Robustness to Semantic Perturbations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36126"
tags: ["流形平滑", "随机平滑", "语义扰动"]
---

# Randomized Manifold Smoothing for Formal Robustness to Semantic Perturbations

提出随机流形平滑，将高斯扰动限制在局部子空间，提供语义扰动鲁棒性证书。

[阅读原文](https://arxiv.org/abs/2611.36126)

## 内容

arXiv:2611.36126v1 Announce Type: cross
Abstract: Model predictions can be sensitive to small, unrelated variations in the input, which questions the reliability of the model. Randomized smoothing provides robustness guarantees against small, adversarial perturbations, giving a certifiably robust predictor for such perturbations. However, these perturbations are applied across all directions of the ambient space, irrespective of the underlying data manifold. Consequently, its guarantees largely cover perturbations of the input that are not seen in reality rather than semantically meaningful variations in the data. To address this, we introduce \textbf{Randomized Manifold Smoothing}, which adapts the smoothing distribution to local data geometry by shaping Gaussian perturbations along principal directions of a locally estimated subspace. This yields anisotropic certificates over locally supported variations while retaining the statistical certification machinery of randomized smoothing. We evaluate manifold smoothing across image classification, semantic segmentation, interpretable concept representations, and vision-language retrieval tasks, including semantic distribution shifts. Across these settings, we show that manifold smoothing consistently preserves task performance while providing stronger robustness guarantees along semantically meaningful perturbations compared to standard randomized smoothing in high-dimensional data and representation spaces.
