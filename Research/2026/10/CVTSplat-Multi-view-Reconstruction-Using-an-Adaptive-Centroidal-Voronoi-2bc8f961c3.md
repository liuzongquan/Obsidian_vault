---
title: "CVTSplat: Multi-view Reconstruction Using an Adaptive Centroidal Voronoi Tessellation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35347"
tags: ["CVTSplat", "Voronoi剖分", "多视图重建"]
---

# CVTSplat: Multi-view Reconstruction Using an Adaptive Centroidal Voronoi Tessellation

用自适应质心Voronoi剖分做多视图重建，单GPU约2.5分钟训练达到有竞争力几何精度。

[阅读原文](https://arxiv.org/abs/2610.35347)

## 内容

arXiv:2610.35347v1 Announce Type: new
Abstract: Voronoi tessellations have recently emerged as an adaptive, space-partitioning discretization for shape and appearance reconstruction from multi-view images. However, the irregular cells they produce make the repeated reconstruction of the tessellation during optimization costly. We therefore explore adaptive centroidal Voronoi tessellations (CVTs), which extend standard CVTs with non-uniform cell sizes while preserving the regular, well-shaped cells that make them efficient to compute. In CVTSplat, cell size is modulated by the evolving signed distance field, concentrating sites near the zero level set while keeping cells nearly centroidal. This regularity lets us specialize the whole pipeline, with GPU algorithms for nearest-neighbor queries and approximate Voronoi construction, and a rasterizer tailored to small, nearly isotropic cells. Our Voronoi construction is 5 to 10 times faster than general-purpose alternatives in this regime. On DTU and BlendedMVS, CVTSplat reaches geometric accuracy competitive with the best Gaussian-splatting surface methods while training in about 2.5 minutes on a single GPU.
