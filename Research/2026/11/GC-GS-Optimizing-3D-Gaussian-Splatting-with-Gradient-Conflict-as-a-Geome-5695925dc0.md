---
title: "GC-GS: Optimizing 3D Gaussian Splatting with Gradient Conflict as a Geometry Signal"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28111"
tags: ["3DGS", "梯度冲突", "几何优化"]
---

# GC-GS: Optimizing 3D Gaussian Splatting with Gradient Conflict as a Geometry Signal

将3DGS训练视为多目标优化，以位置梯度冲突作为几何信号指导致密化与剪枝。

[阅读原文](https://arxiv.org/abs/2611.28111)

## 内容

arXiv:2611.28111v1 Announce Type: new
Abstract: 3D Gaussian Splatting (3DGS) is commonly optimized with multiple reconstruction losses, which naturally forms a multi-objective optimization problem. This issue becomes more pronounced when perceptual losses are introduced to improve visual quality, as different objectives may impose competing update directions on Gaussian primitives and make it difficult to simultaneously improve fidelity, perceptual quality, and representation efficiency. Based on this view, we reformulate 3DGS training as a multi-objective optimization problem and derive selective conflict-aware position updates that reduce interference between competing objectives while preserving the contribution of each loss. We further observe that gradient conflicts persist throughout training and are most severe in Gaussian position parameters, indicating that objective conflict is closely tied to geometry optimization. We therefore treat position-gradient conflict as a geometry-aware signal to guide densification and pruning. Experiments show that our method achieves better rendering performance while improving representation compactness and rendering efficiency over existing 3DGS variants.
