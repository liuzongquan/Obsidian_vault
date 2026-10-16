---
title: "DLOSAC: Joint Spatial-Geometric Image Estimation via Delaunay-Guided Local Optimization RANSAC"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21215"
tags: ["DLOSAC", "RANSAC", "几何估计"]
---

# DLOSAC: Joint Spatial-Geometric Image Estimation via Delaunay-Guided Local Optimization RANSAC

提出DLOSAC，用Delaunay三角剖分联合空间分布与几何一致性优化RANSAC，六个数据集达SOTA。

[阅读原文](https://arxiv.org/abs/2610.21215)

## 内容

arXiv:2610.21215v1 Announce Type: new
Abstract: Reliable image geometric estimation from noisy matching points is typically addressed using RANSAC, often combined with local optimization to refine inliers and model parameters. However, existing paradigms are predominantly residual-centric; even heuristic attempts to enforce spatial uniformity suffer from a sequential, two-stage nature that inherently decouples distribution optimization from geometric refinement, preventing an effective trade-off. In this paper, we propose DLOSAC, a local optimization framework that jointly incorporates both geometric consistency and spatial distribution information. We begin by constructing a Delaunay triangulation over candidate inliers to explicitly encode neighborhood topology. The geometric module introduces an edge-based consistency metric to evaluate geometric errors, while the spatial module derives distribution descriptors from triangle areas and edge attributes to quantify the clustering of inliers. Finally, we combine edge-based geometric constraints, spatial distribution regularization, and traditional point-level geometric constraints to improve the quality of geometric parameters. Extensive experiments on six publicly available real-world datasets, covering three types of geometric estimation tasks, achieve state-of-the-art performance.
