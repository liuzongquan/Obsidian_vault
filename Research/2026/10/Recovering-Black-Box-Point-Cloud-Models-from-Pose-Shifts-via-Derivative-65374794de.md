---
title: "Recovering Black-Box Point Cloud Models from Pose Shifts via Derivative-Free Optimization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34850"
tags: ["CanDO", "无导数优化", "点云鲁棒性"]
---

# Recovering Black-Box Point Cloud Models from Pose Shifts via Derivative-Free Optimization

仅用前向查询的无导数测试时规范化方法，恢复点云模型在旋转偏移下76%的oracle差距。

[阅读原文](https://arxiv.org/abs/2610.34850)

## 内容

arXiv:2610.34850v1 Announce Type: new
Abstract: Point cloud models are increasingly deployed through score-only black-box interfaces. Under this access model, test-time rotations outside the training distribution can substantially degrade performance. Although existing mitigations such as equivariant retraining and gradient-based adaptation are effective, they are infeasible without access to model weights or gradients. To address this limitation, we propose CanDO, a test-time canonicalization method that recovers lost performance using only forward queries. Specifically, CanDO searches for an input transformation that maximizes model confidence and uses derivative-free optimization to perform this search without gradients. We further identify three conditions for successful recovery: a training augmentation gap, an accuracy-aligned confidence surrogate, and global search over a multi-modal objective. Across multiple architectures and benchmarks, CanDO recovers 76% of the oracle gap under azimuthal misorientation and 51% under arbitrary SO(3) rotations for object part segmentation. These results show that frozen score-only point cloud models can recover from rotation-induced distribution shifts through post-deployment canonicalization alone.
