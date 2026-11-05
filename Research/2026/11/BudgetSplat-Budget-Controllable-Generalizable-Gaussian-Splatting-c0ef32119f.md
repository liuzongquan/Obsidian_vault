---
title: "BudgetSplat: Budget-Controllable Generalizable Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06593"
tags: ["BudgetSplat", "高斯泼溅", "预算可控"]
---

# BudgetSplat: Budget-Controllable Generalizable Gaussian Splatting

提出预算可控的前馈3D高斯泼溅框架BudgetSplat，单模型支持多种压缩比与视角数而无需重训。

[阅读原文](https://arxiv.org/abs/2611.06593)

## 内容

arXiv:2611.06593v1 Announce Type: new
Abstract: Feed-forward 3D Gaussian Splatting enables efficient generalizable novel view synthesis, but existing pixel-aligned methods often generate highly redundant Gaussian primitives, causing the final representation size and rendering cost to grow rapidly with image resolution and the number of input views. We propose BudgetSplat, a budget-controllable feed-forward framework that adapts the final Gaussian representation to a user-specified preservation ratio. Rather than treating compaction as simple importance ranking, we formulate it as a joint problem of importance estimation, spatial coverage, and cross-view redundancy. A single trained model supports varying numbers of context views and multiple test-time budgets without per-budget retraining or per-scene compression. To realize this formulation, Intra-Cross Mask Supervision provides structure-, coverage-, and redundancy-aware guidance for learning Gaussian importance, while budget-conditioned feature modulation adapts Gaussian opacity and attributes to the requested preservation ratio. Coverage-Aware Budget Selection further combines patch-wise pre-selection, view-wise opacity ranking, and 3D redundancy suppression to construct compact yet spatially distributed Gaussian representations. Experiments on indoor reconstruction and cross-dataset generalization demonstrate consistent quality--size trade-offs across different input view counts and preservation ratios, substantially reducing final representation storage and rendering cost while preserving rendering quality.
