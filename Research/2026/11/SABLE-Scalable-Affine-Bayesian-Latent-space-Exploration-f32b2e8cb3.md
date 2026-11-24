---
title: "SABLE: Scalable Affine Bayesian Latent-space Exploration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.31495"
tags: ["SABLE", "贝叶斯优化", "高维潜空间"]
---

# SABLE: Scalable Affine Bayesian Latent-space Exploration

提出仿射贝叶斯代理的高维潜空间优化方法，保持样本效率并把决策时间降至毫秒级。

[阅读原文](https://arxiv.org/abs/2610.31495)

## 内容

arXiv:2610.31495v3 Announce Type: replace-cross
Abstract: Complex objects such as engineering designs and proteins are often difficult to optimise because their design spaces exhibit high-dimensional structure and objective evaluations are expensive. Generative models provide continuous latent representations, but their latent spaces can have thousands to tens of thousands of dimensions, creating a regime where the latent dimension $D$ exceeds the evaluation budget. We introduce SABLE, a Bayesian optimisation method for high-dimensional latent spaces with an isotropic distribution and limited budget. SABLE uses a Bayesian affine surrogate for prediction and acquisition, treating higher-order structure as surrogate discrepancy. After $N$ observations, the slope update has dimension at most $N-1$, yielding a decomposition of each query into an in-span component optimised by expected improvement (EI) in at most $N$ dimensions and an off-span component governed by a scalar norm. We show that the off-span norm implicitly selected by affine EI can lead to underexploration, and SABLE instead prescribes it using an exploration schedule, without restricting search to a learned subspace. An efficient recompression scheme reduces information to $\mathcal O(M)$ pseudo-observations, bringing the overall time complexity per step to $\mathcal O(M^2D+M^3+D\log D)$ while keeping parameter inference, prediction, and acquisition decisions to tens of milliseconds. Across synthetic benchmarks and latent-space optimisation tasks, SABLE achieves high sample efficiency and reduces decision time by several orders of magnitude at large budgets.
