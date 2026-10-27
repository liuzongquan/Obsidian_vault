---
title: "GaussianSpline: Adaptive B\\'ezier Splines for Highly Dynamic 4D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35224"
tags: ["GaussianSpline", "4D高斯", "Bézier样条"]
---

# GaussianSpline: Adaptive B\'ezier Splines for Highly Dynamic 4D Gaussian Splatting

用自适应非均匀分段三次Bézier样条建模逐高斯运动，提升高动态场景4D重建质量。

[阅读原文](https://arxiv.org/abs/2610.35224)

## 内容

arXiv:2610.35224v1 Announce Type: cross
Abstract: We present GaussianSpline, a dynamic 4D Gaussian Splatting method that models per-Gaussian motion using adaptive, non-uniform piecewise cubic B\'ezier splines. Unlike approaches based on global deformations, fixed-order polynomials, or uniformly parameterized splines, GaussianSpline jointly learns the B\'ezier control points and the temporal partition of each Gaussian's trajectory. This adaptive representation allocates greater temporal capacity to highly dynamic regions while maintaining compact trajectories for near-static regions, enabling high-fidelity reconstruction of complex and rapidly changing motion. To jointly achieve globally smooth motion and local adaptivity, we enforce $G^1$ continuity between consecutive B\'ezier segments using a reflection-based constraint on their control points. This produces smooth, fully differentiable trajectories while preserving the flexibility of non-uniform temporal parameterization. Experiments on the Neural 3D Video benchmark, the Google Immersive dataset, as well as on synthetic scenes demonstrate that GaussianSpline substantially improves reconstruction quality in scenes with highly non-uniform and challenging dynamics, while maintaining competitive performance on general dynamic scenes compared with state-of-the-art 4D Gaussian Splatting methods.
