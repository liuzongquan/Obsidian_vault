---
title: "MeshCone: Second-Order Cone Programming for Geometrically-Constrained Mesh Enhancement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2412.08484"
tags: ["MeshCone", "二阶锥规划", "网格细化"]
---

# MeshCone: Second-Order Cone Programming for Geometrically-Constrained Mesh Enhancement

MeshCone用二阶锥规划做参考几何引导的网格细化，56类ShapeNet对象优于拉普拉斯平滑。

[阅读原文](https://arxiv.org/abs/2412.08484)

## 内容

arXiv:2412.08484v5 Announce Type: replace-cross
Abstract: Modern mesh generation pipelines whether learning-based or classical often produce outputs requiring post-processing to achieve production-quality geometry. This work introduces MeshCone, a convex optimization framework for guided mesh refinement that leverages reference geometry to correct deformed or degraded meshes. We formulate the problem as a second-order cone program where vertex positions are optimized to align with target geometry while enforcing smoothness through convex edge-length regularization. MeshCone performs geometry-aware optimization that preserves fine details while correcting structural defects. We demonstrate robust performance across 56 diverse object categories from ShapeNet and ThreeDScans, achieving superior refinement quality compared to Laplacian smoothing and unoptimized baselines while maintaining sub-second inference times. MeshCone is particularly suited for applications where reference geometry is available, such as mesh-from-template workflows, scan-to-CAD alignment, and quality assurance in asset production pipelines.
