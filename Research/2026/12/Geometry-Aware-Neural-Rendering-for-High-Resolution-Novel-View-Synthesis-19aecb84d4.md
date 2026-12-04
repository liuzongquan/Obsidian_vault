---
title: "Geometry-Aware Neural Rendering for High-Resolution Novel View Synthesis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04927"
tags: ["GeoSharp", "3DGS", "2K新视角"]
---

# Geometry-Aware Neural Rendering for High-Resolution Novel View Synthesis

GeoSharp用低分辨率可靠几何引导高分辨率外观重建，在三个基准上实现2K新视角合成最优且高效。

[阅读原文](https://arxiv.org/abs/2612.04927)

## 内容

arXiv:2612.04927v1 Announce Type: new
Abstract: High-resolution feed-forward 3D Gaussian Splatting (3DGS) remains constrained by costly geometric reconstruction and difficulty preserving fine appearance details. Rendering refiners can improve visual quality but may produce source-inconsistent details when cross-view correspondences are learned implicitly. We present GeoSharp, a geometry-aware neural rendering framework that uses reliable coarse geometry to guide high-resolution appearance reconstruction at both the primitive and image levels. Specifically, we construct point-wise neural Gaussian primitives on shared 3D points recovered from low-resolution geometry, encoding high-resolution source appearance in compact features for lightweight image-space decoding. A geometry-aware refinement network then uses Gaussian-derived correspondences and deformable source feature aggregation to recover source-consistent details in a single forward pass. Extensive experiments on three benchmarks demonstrate that GeoSharp achieves state-of-the-art performance in 2K novel view synthesis, while maintaining high rendering and refinement efficiency.
