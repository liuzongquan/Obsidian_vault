---
title: "Watertight Mesh Optimization of Textured Objects"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25414"
tags: ["MODL", "水密三角网格", "3D重建"]
---

# Watertight Mesh Optimization of Textured Objects

提出MODL框架，直接在封闭三角网格上联合优化几何与视角相关外观，提升网格内在质量。

[阅读原文](https://arxiv.org/abs/2611.25414)

## 内容

arXiv:2611.25414v1 Announce Type: new
Abstract: When reconstructing high-quality 3D assets from images, existing approaches often excel at one objective while compromising another, and frequently overlook the intrinsic quality of the reconstructed surfaces. We present MODL, a framework that jointly optimizes geometry and view-dependent appearance directly on a watertight triangle mesh. Our approach combines Laplacian-preconditioned optimization for smooth vertex updates with curvature-adaptive remeshing to preserve fine details and well-shaped triangles. The triangle mesh is optimized subject to multi-view normalized cross-correlation constraints, but without segmentation, geometric supervision or alpha-blending. Evaluations on object reconstruction datasets demonstrate that MODL achieves competitive novel-view synthesis while producing geometrically accurate models with superior intrinsic mesh quality. Our results highlight the potential of direct mesh optimization to unify photorealistic rendering, geometric reconstruction, and practical 3D asset creation.
