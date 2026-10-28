---
title: "GeoGSplat: Geometry-Grounded Non-Pixel-Aligned Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36760"
tags: ["GeoGSplat", "高斯泼溅", "新视角合成"]
---

# GeoGSplat: Geometry-Grounded Non-Pixel-Aligned Gaussian Splatting

提出GeoGSplat在非像素对齐框架引入几何先验，用双分支编码和层次解码提升大视角重建。

[阅读原文](https://arxiv.org/abs/2610.36760)

## 内容

arXiv:2610.36760v1 Announce Type: new
Abstract: Feed-forward Gaussian Splatting enables efficient novel view synthesis, but pixel-aligned prediction makes the primitive count grow with image resolution and view count, leading to substantial redundancy and increased computational cost. Non-pixel-aligned methods address this limitation by predicting a fixed number of Gaussians. Without explicit ray and depth constraints, these methods yield misplaced Gaussian centers, causing rendering artifacts under large viewpoint changes. To address this issue, we introduce GeoGSplat, a geometry-grounded feed-forward model that explicitly incorporates geometric priors into the non-pixel-aligned framework. A dual-branch encoder constructs Anchors and Triplane to capture coarse 3D structure and fine-grained scene features, respectively. Subsequently, a hierarchical decoder progressively decodes dense 3D points and Gaussian primitives, enabling 3D reconstruction and novel view synthesis. GeoGSplat surpasses both state-of-the-art pixel-aligned and non-pixel-aligned Gaussian Splatting methods on DTU and NRGBD in terms of novel view synthesis and reconstruction. The advantage of our geometry-grounded paradigm further increases as target viewpoints move farther from the input cameras, demonstrating stronger generalization to large viewpoint changes. Project Page: https://comedy0913.github.io/projects/geogsplat
