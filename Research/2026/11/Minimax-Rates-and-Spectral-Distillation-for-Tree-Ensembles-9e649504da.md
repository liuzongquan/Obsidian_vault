---
title: "Minimax Rates and Spectral Distillation for Tree Ensembles"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.11841"
tags: ["树集成", "极小极大率", "谱蒸馏"]
---

# Minimax Rates and Spectral Distillation for Tree Ensembles

从谱视角给出随机森林极小极大最优收敛率，并蒸馏出小几个数量级的模型。

[阅读原文](https://arxiv.org/abs/2605.11841)

## 内容

arXiv:2605.11841v2 Announce Type: replace-cross
Abstract: Tree ensembles such as random forests (RFs) and gradient boosting machines (GBMs) are among the most widely used supervised learners, yet their theoretical properties remain incompletely understood. We adopt a spectral perspective on these algorithms, with two main contributions. First, we derive minimax-optimal convergence for RF regression, showing that, under mild regularity conditions on tree growth, the eigenvalue decay of the induced kernel operator governs the statistical rate. Second, we exploit this spectral viewpoint to develop compression schemes for tree ensembles. For RFs, leading eigenfunctions of the kernel operator capture the dominant predictive directions; for GBMs, leading singular vectors of the smoother matrix play an analogous role. Learning nonlinear maps for these spectral representations yields distilled models that are orders of magnitude smaller than the originals while maintaining competitive predictive performance. Our methods compare favorably to state of the art algorithms for forest pruning and rule extraction, with applications to resource constrained computing.
