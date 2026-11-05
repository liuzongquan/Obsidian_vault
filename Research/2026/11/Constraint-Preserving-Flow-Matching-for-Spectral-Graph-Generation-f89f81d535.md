---
title: "Constraint-Preserving Flow Matching for Spectral Graph Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05436"
tags: ["LaSFM", "谱图生成", "流匹配"]
---

# Constraint-Preserving Flow Matching for Spectral Graph Generation

提出LaSFM，在Stiefel流形上保持拉普拉斯零空间约束做谱图生成，并支持属性引导。

[阅读原文](https://arxiv.org/abs/2611.05436)

## 内容

arXiv:2611.05436v1 Announce Type: cross
Abstract: Spectral graph generation models graphs through the eigenvalues and eigenvectors of their Laplacians, providing a compact and continuous alternative to direct graph construction. However, these eigensystems must retain the structural properties of graph Laplacians. Existing approaches preserve eigenvector orthonormality but do not enforce the Laplacian nullspace constraint, potentially producing eigensystems inconsistent with Laplacian structure. To address this, we introduce Laplacian-Constrained Stiefel Flow Matching (LaSFM), which preserves the nullspace condition alongside eigenvector orthonormality and positive eigenvalues during generation. We characterize the underlying constrained Stiefel manifold and formulate flow matching on it. We further extend LaSFM to property-guided generation, steering samples toward desired graph properties while maintaining these constraints. Experiments demonstrate improved performance on both spectral and graph-level metrics, along with better alignment with target properties.
