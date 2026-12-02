---
title: "Generative Shape Reconstruction with Geometry-Guided Langevin Dynamics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.27016"
tags: ["GGL", "形状重建", "Langevin"]
---

# Generative Shape Reconstruction with Geometry-Guided Langevin Dynamics

提出GGL，将无条件生成先验与几何引导Langevin动力学交替，用于点云形状重建。

[阅读原文](https://arxiv.org/abs/2603.27016)

## 内容

arXiv:2603.27016v2 Announce Type: replace-cross
Abstract: We present GGL, a novel iterative method for shape reconstruction from point clouds leveraging an unconditioned generative model as a prior. Under ideal conditions, iterative optimization-based methods can reliably find a surface interpolating the input point cloud while filtering out moderate levels of noise. Yet, such methods struggle in realistic conditions, such as partial measurements or extreme sparsity. We therefore propose complementing the optimization process with a generative model, which models the distribution of 3D shapes in latent space but lacks strong measurement consistency. To leverage the generative prior in the optimization process, we develop Geometry-Guided Langevin dynamics (GGL), a simple yet versatile approach for shape reconstruction. Our method starts with a noise-free but geometrically inaccurate latent, which is then refined by alternating score-based Langevin dynamics and gradient-based guidance, ensuring that the shape stays consistent with both the prior and the input point cloud at every step. Our method efficiently leverages the prior to generatively reconstruct realistic shapes, while maintaining the measurement consistency of optimization-based methods.
