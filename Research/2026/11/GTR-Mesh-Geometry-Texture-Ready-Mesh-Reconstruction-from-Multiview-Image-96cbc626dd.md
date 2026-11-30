---
title: "GTR-Mesh: Geometry-Texture-Ready Mesh Reconstruction from Multiview Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37259"
tags: ["GTR-Mesh", "网格重建", "纹理图集"]
---

# GTR-Mesh: Geometry-Texture-Ready Mesh Reconstruction from Multiview Images

提出GTR-Mesh可微管线，从多视图图像重建水密自适应带纹理三角网格。

[阅读原文](https://arxiv.org/abs/2611.37259)

## 内容

arXiv:2611.37259v1 Announce Type: new
Abstract: We present GTR-Mesh, a fully differentiable pipeline that directly reconstructs watertight, adaptive, textured triangle meshes of unbounded scenes from multiview images. We tetrahedralize a point-based SDF representation and employ multiple implicit surfaces to induce non-local gradient flow for shape and appearance optimization. Surfaces are rendered with a novel differentiable triangle rasterizer with analytic anti-aliasing and progressively collapsed into a single opaque, watertight surface free of self-intersections. Gradient-driven refinement of the point cloud adds geometry only where the scene demands it. Appearance is modeled by a volumetric multi-resolution hash grid, which decouples view-independent color details from geometric resolution. After optimization, the hash grid is baked into a 2D texture atlas, yielding textured meshes in a shared-vertex representation. GTR-Mesh represents scenes with up to 3.7$\times$ fewer vertices than other watertight mesh reconstruction methods while achieving higher quality and rendering speed in novel view synthesis.
