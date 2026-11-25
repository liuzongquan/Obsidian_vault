---
title: "Sub-Riemannian structure for Oriented Point Clouds"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32361"
tags: ["亚黎曼", "定向点云", "接触度量"]
---

# Sub-Riemannian structure for Oriented Point Clouds

为定向点云定义亚黎曼接触度量，作为PointNet++聚合的替换项改善近接触处分割并减少特征泄漏。

[阅读原文](https://arxiv.org/abs/2611.32361)

## 内容

arXiv:2611.32361v1 Announce Type: new
Abstract: Many frameworks dealing with 3D (oriented) point clouds define locality in the ambient Euclidean space: $k$-nearest-neighbor graphs and radius balls in $\mathbb{R}^3$ are critical to define which points are "close to one another" and should exchange information. This can unintentionally merge sampled surfaces that are close in space but geometrically distinct such as the two faces of a thin leaf. Then, features are more prone to leak across boundaries which hinder performance. To address this, we propose to define a sub-Riemannian contact metric on position-orientation space $\mathbb{M}=\mathbb{R}^3\times \mathbb{S}^2$: points are lifted to $(x,n)$ with $n$ a surface normal, and "motion" is constrained to a non-holonomic horizontal distribution in which spatial velocity must stay in the plane orthogonal to the normal which can reorient at a cost. From this, we derive an explicit score, which locally approximate the distance, to compare oriented points for downstream tasks. We report improved segmentation and correspondence accuracy near contact when using the score as a drop-in change inside PointNet++ aggregation mechanism as well as reduced leakage when using it to simulate heat diffusion on oriented points.
