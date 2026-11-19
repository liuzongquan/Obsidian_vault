---
title: "TetraCoder: Adaptive Tetrahedral Encoding for Neural Fields"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18267"
tags: ["TetraCoder", "四面体编码", "神经场"]
---

# TetraCoder: Adaptive Tetrahedral Encoding for Neural Fields

提出单分辨率无哈希自适应四面体编码 TetraCoder，在隐式 SDF 与显式网格间建立精确对应，加速拟合、新视角合成与几何编辑。

[阅读原文](https://arxiv.org/abs/2611.18267)

## 内容

arXiv:2611.18267v3 Announce Type: replace-cross
Abstract: Implicit and explicit representations of geometry are central in computer graphics applications and come with their pros and cons. With surface sampling being faster on explicit representations and spatial queries being faster on implicit representations, finding efficient conversions between them is a highly desirable property. We present TetraCoder, a single resolution hash-free adaptive tetrahedral encoding that links an explicit tetrahedral spatial encoder with an underlying implicit signed distance field (SDF). The resulting hybrid implicit-explicit space is continuous piecewise affine (CPWA) by design, allowing to obtain an exact correspondence between the implicit SDF and the explicit analytic mesh. TetraCoder's design comes with additional perks, in particular: (a) it scales better than multi-resolution encoding methods due to its single resolution optimizable grid, (b) unlike hash-based methods, it is not affected by collisions, (c) it enables fast tetrahedral ray-tracing, geometry and appearance editing, directly through its adaptive tetrahedral scaffold. We demonstrate the versatility of TetraCoder by showing an improvement over state-of-the-art methods on multiple tasks: 2D/3D fitting from images and point clouds, 3D novel view synthesis, 3D reconstruction, and geometry/appearance editing.
