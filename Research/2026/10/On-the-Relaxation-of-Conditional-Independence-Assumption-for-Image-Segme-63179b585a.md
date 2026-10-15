---
title: "On the Relaxation of Conditional Independence Assumption for Image Segmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.38930"
tags: ["RankSEG-DEP", "空间局部依赖", "图像分割"]
---

# On the Relaxation of Conditional Independence Assumption for Image Segmentation

用空间局部依赖结构替代条件独立假设，并通过倒数矩近似与固定点优化将复杂度降至O(d log d)，在低对比度与小目标分割场景优于argmax与CIA版RankSEG。

[阅读原文](https://arxiv.org/abs/2609.38930)

## 内容

arXiv:2609.38930v2 Announce Type: replace-cross
Abstract: In semantic segmentation, a recent line of RankSEG methods directly optimizes Dice/IoU scores at inference time, improving alignment with evaluation metrics without modifying model training. Despite its theoretical and empirical success, RankSEG relies on the restrictive Conditional Independence Assumption (CIA), which ignores crucial label correlations and therefore degrades performance in ambiguous or low-contrast scenarios. However, accounting for full label dependence is computationally prohibitive, requiring $\mathcal{O}(d^3)$ time. To address this, we replace the CIA with a Spatially Localized Dependence (SLD) structure that captures local label correlations while keeping the dependence model tractable. We further overcome the remaining computational bottleneck via a Reciprocal Moment Approximation coupled with a novel fixed-point optimization strategy that eliminates exhaustive search. The proposed algorithm achieves a highly practical $\mathcal{O}(d \log d)$ complexity and consistently outperforms conventional argmax and CIA-based RankSEG across diverse segmentation benchmarks. Improvements are significant in low-contrast or small-object scenarios, where label dependence offers valuable signals complementary to image information for accurate segmentation. The code of experiments is available at https://github.com/ZixunWang/RankSEG-DEP.
