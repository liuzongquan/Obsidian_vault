---
title: "Self-Geometry: GT-Free and Plug-and-Play Test-Time Adaptation for Geometrically Consistent 3D Vision Foundation Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.10708"
tags: ["Self-Geometry", "测试时适应", "3D基础模型"]
---

# Self-Geometry: GT-Free and Plug-and-Play Test-Time Adaptation for Geometrically Consistent 3D Vision Foundation Models

提出即插即用测试时适应流程Self-Geometry，用2D像素对应作为伪真值施加多视图几何约束，提升六种3D基础模型的位姿与几何估计。

[阅读原文](https://arxiv.org/abs/2608.10708)

## 内容

arXiv:2608.10708v3 Announce Type: replace
Abstract: Recent vision foundation models predict camera poses and dense scene geometry in a single forward pass without per-scene optimization and achieve strong performance across diverse benchmarks. However, these models predict without enforcing explicit multi-view geometric constraints, and multi-view geometric inconsistency can therefore arise in their predictions. To address this inconsistency, a recent test-time adaptation method adapts the model through feature-level self-distillation, but leaves explicit multi-view geometric constraints unenforced. In this paper, we propose Self-Geometry, a plug-and-play test-time adaptation pipeline that directly imposes explicit multi-view geometric constraints using 2D pixel correspondences as pseudo ground truth. Our Self-Geometry consists of geometric disentanglement optimization, which combines the multi-view consistency and epipolar consistency losses with gradient disentanglement to resolve the gradient conflict between them; frame angular-neighbor, a view sampler based on SO(3) geodesic distances that reduces the cost of adaptation; and lightweight test-time adaptation, which adapts the pretrained models via low-rank adaptation. Our Self-Geometry improves both pose estimation and geometry estimation on average across six vision foundation models (VGGT, $\pi^3$, DA3-Giant/Large/Base/Small) and four benchmarks (7Scenes, ETH3D, ScanNet++, HiRoom).
