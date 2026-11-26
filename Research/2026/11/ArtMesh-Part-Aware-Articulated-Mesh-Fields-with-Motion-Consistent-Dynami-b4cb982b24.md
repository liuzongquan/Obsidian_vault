---
title: "ArtMesh: Part-Aware Articulated Mesh Fields with Motion-Consistent Dynamics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.16582"
tags: ["ArtMesh", "铰接物体", "网格重建"]
---

# ArtMesh: Part-Aware Articulated Mesh Fields with Motion-Consistent Dynamics

提出网格原生ArtMesh重建铰接物体，并构建Articulate-100基准。

[阅读原文](https://arxiv.org/abs/2605.16582)

## 内容

arXiv:2605.16582v2 Announce Type: replace
Abstract: We present ArtMesh, a mesh-native method for reconstructing articulated objects explicitly as connected triangle meshes with per-part rigid motion from multi-view observations in start and end states. Existing 3D Gaussian Splatting pipelines for articulated reconstruction inherit the unstructured point-based geometry of their splatting base, which provides no surface topology for reasoning about part boundaries or enforcing motion consistency along the object's connectivity. ArtMesh instead builds on a mesh-based differentiable rendering backbone, enabling part-aware dynamics to act directly on the structured topology. To make the topology compatible with articulation, we introduce part-aware restricted Delaunay remeshing, producing connected submeshes whose triangles do not cross semantic part boundaries. The dynamic mesh field then optimizes articulation using bidirectional Vertex-wise Motion Consistency on transported mesh vertices and Pixel-wise Motion Consistency on rendered images. We introduce Articulate-100, a new benchmark of 100 articulated objects spanning 16 PartNet-Mobility categories. On this benchmark, given ground-truth part masks, ArtMesh achieves the best aggregate joint-axis estimation and part-level geometric reconstruction among prior 3DGS-based pipelines, with the largest gains on objects with many movable parts.
