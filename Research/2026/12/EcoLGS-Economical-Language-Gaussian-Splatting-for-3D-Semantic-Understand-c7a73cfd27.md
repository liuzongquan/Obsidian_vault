---
title: "EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03828"
tags: ["EcoLGS", "语言高斯泼溅", "3D语义"]
---

# EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding

EcoLGS将稠密高斯表示为稀疏语义场，预算降低约10倍仍保持开放词汇2D/3D理解性能。

[阅读原文](https://arxiv.org/abs/2612.03828)

## 内容

arXiv:2612.03828v1 Announce Type: new
Abstract: Language Gaussian Splatting (LGS) enables open-vocabulary interaction with 3D scenes, but assigning high-dimensional semantic features to large scene Gaussians requires substantial storage and computational costs. A straightforward solution is to compress the RGB Gaussian representation before constructing the semantic fields. However, naive subsampling degrades semantic performance, while rendering-based compression remains costly. We introduce EcoLGS, which represents the dense Gaussian Splatting as a sparse semantic field. EcoLGS has three stages: Importance Sampling, Position-Fixed RGB Refinement, and Feature Lifting. Given a controlled budget, Importance Sampling ranks the dense Gaussians by a deterministic score of their native Gaussian attributes and keeps the top M. Position-Fixed RGB Refinement then optimizes their scales, rotations, opacities, and colors with a photometric loss, so that the few retained Gaussians cover the whole scene space.~Finally, training-free multi-view lifting assigns a language feature to each Gaussian. Experiments demonstrate that EcoLGS achieves state-of-the-art 2D and 3D open-vocabulary understanding under tight Gaussian budgets, maintaining performance comparable to dense representations while requiring 10.X less budget. Beyond open-vocabulary understanding, EcoLGS enables efficient scene-level relational understanding by preserving rich semantic information with far fewer Gaussians, supporting applications such as 3D scene graph generation, GaussianVLM reasoning, and feed-forward 3DGS encoding in complex environments. Our source code will be publicly available.
