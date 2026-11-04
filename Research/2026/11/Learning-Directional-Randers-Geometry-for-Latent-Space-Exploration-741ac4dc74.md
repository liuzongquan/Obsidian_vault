---
title: "Learning Directional Randers Geometry for Latent-Space Exploration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03675"
tags: ["Finsler-Randers", "潜空间", "非对称距离"]
---

# Learning Directional Randers Geometry for Latent-Space Exploration

提出Finsler-Randers度量学习框架，用方向相关距离刻画潜空间中不可逆的顺序过程，改进插值与外推。

[阅读原文](https://arxiv.org/abs/2611.03675)

## 内容

arXiv:2611.03675v1 Announce Type: cross
Abstract: Deep neural networks extract powerful latent representations from images, enabling fast and efficient downstream analysis. However, these latent spaces lack explicit geometric structure, leading to possibly poor interpolation fidelity and misleading extrapolation. Latent interpolation techniques assume symmetric transition costs which are often not the case for real world data. Their symmetric nature cannot capture directional processes, such as disease progression, where certain transitions are impossible (e.g. tumor growth dynamics or cognitive improvement in Alzheimer's disease). Although Riemannian metrics extend Euclidean geometry by incorporating curvature, they remain symmetric. We show that understanding asymmetry and not curvature alone directly addresses these problems. To do so we propose a new Finsler-Randers metric learning framework. It incorporates direction-dependent distances, thus enabling the computation of trajectories respecting monotonic sequential constraints. We demonstrate its potential for interpolation and extrapolation on controlled cross-sectional datasets.
