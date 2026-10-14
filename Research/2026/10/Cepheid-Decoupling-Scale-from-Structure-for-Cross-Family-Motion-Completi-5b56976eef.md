---
title: "Cepheid: Decoupling Scale from Structure for Cross-Family Motion Completion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18871"
tags: ["Cepheid", "运动补全", "跨族泛化"]
---

# Cepheid: Decoupling Scale from Structure for Cross-Family Motion Completion

提出将残差结构与物理尺度解耦的无量纲先验，实现跨几何族的稀疏到稠密运动补全。

[阅读原文](https://arxiv.org/abs/2610.18871)

## 内容

arXiv:2610.18871v1 Announce Type: new
Abstract: Sparse-to-dense motion completion recovers dense mesh motion from sparse vertex displacements. Residual priors trained on one geometry family frequently fail to beat parameter-free harmonic extension off-family. Moreover, cross-family training meets a scaling barrier: residual amplitude varies by more than an order of magnitude across geometry families and collapses as observations become denser. Since this scale depends on unknown target motion, it cannot be measured directly at test time. We decouple residual structure from physical scale by learning a dimensionless prior, estimating amplitude from observables and a lightweight correction fitted only on training sources. Our unified model surpasses harmonic extension across all evaluated families, including unseen cloth and legged bodies, without skeletons, registration, or cross-mesh correspondence. The same prior applies without retraining to point-tracked animal video and a robot grasping a soft body. Project page: https://su-terry.github.io/cepheid-website/
