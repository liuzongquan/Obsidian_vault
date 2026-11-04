---
title: "Unified Loss-Aware Density Control for 3D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02044"
tags: ["3DGS", "密度控制", "损失感知"]
---

# Unified Loss-Aware Density Control for 3D Gaussian Splatting

将3D高斯泼溅的自适应密度控制重构为局部损失下降决策，用泰勒近似指导分裂、克隆与不透明度衰减。

[阅读原文](https://arxiv.org/abs/2611.02044)

## 内容

arXiv:2611.02044v2 Announce Type: replace
Abstract: The efficiency and fidelity of 3D Gaussian Splatting critically depend on adaptive density control, which grows and suppresses Gaussian primitives throughout optimization. However, the standard pipeline still relies on heuristic view-space gradients, scale thresholds, and global opacity resets, rather than explicitly assessing the loss-reducing effect of each split, clone, or opacity update. This mismatch can allocate primitives to already-sufficient regions, miss under-reconstructed structures, and destabilize training through blanket opacity changes. In this work, we recast adaptive density control as a collection of local loss-reduction decisions. We derive efficient Taylor-based per-Gaussian surrogates that predict the objective change caused by three primitive-level operations: splitting, cloning, and opacity decay. This yields a unified loss-aware framework with three components. First, we extend second-order splitting to a normalized joint position-scale space, enabling children to adapt not only their locations but also their anisotropic extents. Second, we formulate duplicate cloning as a surrogate minimization problem, selecting only Gaussians whose duplicated contribution is predicted to improve reconstruction and assigning each child a principled opacity. Third, we replace global opacity reset with selective soft opacity decay that weakens harmful primitives while preserving useful ones. Across standard 3DGS benchmarks, our method produces more targeted primitive allocation and achieves improved rendering quality with comparable or smaller Gaussian budgets compared to baselines.
