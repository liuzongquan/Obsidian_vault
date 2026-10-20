---
title: "Graph-Regularized Synthetic Control for Stable Counterfactual Estimation under Donor Redundancy"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24113"
tags: ["合成控制", "图正则", "反事实估计"]
---

# Graph-Regularized Synthetic Control for Stable Counterfactual Estimation under Donor Redundancy

提出图正则合成控制Graph-SC，以拉普拉斯惩罚提升供体冗余情形的权重稳定性并保持匹配精度。

[阅读原文](https://arxiv.org/abs/2610.24113)

## 内容

arXiv:2610.24113v1 Announce Type: cross
Abstract: Synthetic control methods estimate counterfactual outcomes by weighting untreated donor units to match a treated unit before treatment. In recent applications, however, the donor pool can be large, highly correlated, and short in pre-treatment history, yielding many near-equivalent solutions with unstable and difficult-to-interpret donor weights. We propose Graph-Regularized Synthetic Control (Graph-SC), a convex estimator that augments the classical pre-treatment matching objective with a graph Laplacian penalty. The graph encodes similarity among donor trajectories, encouraging coherent weights over structurally related donors while preserving the transparency of synthetic controls. We provide theoretical results characterizing the bias-variance tradeoff induced by graph regularization and establish efficient convergence guarantees with an accelerated proximal gradient method. Across a controlled simulation under donor redundancy, the California Proposition 99 benchmark, and observational counterfactual analyses on the Waymo Open Motion Dataset, Graph-SC improves weight stability, reduces sensitivity to redundant donor pools, and maintains competitive pre- and post-treatment accuracy relative to classical and regularized synthetic control baselines. Our results suggest that graph regularization is most valuable not as a universal accuracy booster, but as a principled mechanism for selecting stable and interpretable counterfactuals from near-equivalent synthetic controls with comparable pre-treatment fit.
