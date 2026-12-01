---
title: "FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41893"
tags: ["FlowSplat", "高斯泼溅", "归一化流"]
---

# FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows

用归一化流建模场景条件的三维分布，实现前馈稀疏视角重建并可调节基元采样预算。

[阅读原文](https://arxiv.org/abs/2611.41893)

## 内容

arXiv:2611.41893v1 Announce Type: new
Abstract: Gaussian Splatting has become a widely adopted 3D scene representation, combining high visual fidelity with fast rendering. Although the local appearance of primitives is relatively straightforward to optimize, allocating a finite set of primitives across an entire scene is a challenging global optimization problem. Per-scene optimization techniques typically address this through heuristics for initialization, densification, and pruning. In feed-forward reconstruction, where these heuristics are difficult to apply, primitive allocation often relies on pixel-aligned prediction or decoders with learned queries that have fixed budgets. We introduce FlowSplat, a feed-forward scene reconstruction model that learns to predict a global primitive allocation by modeling a scene-conditioned continuous distribution over 3D space. We represent this distribution using normalizing flows, trained end-to-end from rendering losses without direct 3D supervision. By sampling primitive positions from a continuous distribution, FlowSplat decouples the primitive count from the model architecture, allowing a single model to operate across a wide range of inference-time sampling budgets. FlowSplat achieves state-of-the-art reconstruction quality with fewer primitives than prior methods, and further improves with larger primitive counts at inference time, without additional training.
