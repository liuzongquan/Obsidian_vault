---
title: "UAV3DCrop: Benchmarking 3D Reconstruction in Repeated Multi-Angle UAV Crop Surveys"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.06404"
tags: ["UAV3DCrop", "3D重建基准", "作物监测"]
---

# UAV3DCrop: Benchmarking 3D Reconstruction in Repeated Multi-Angle UAV Crop Surveys

发布UAV3DCrop基准，用多季重复多角度无人机测绘评估NeRF、3DGS与前馈重建方法的农业几何精度。

[阅读原文](https://arxiv.org/abs/2608.06404)

## 内容

arXiv:2608.06404v2 Announce Type: replace
Abstract: Three-dimensional crop monitoring supports precision agriculture by tracking plant structure and growth at field scale. Modern 3D reconstruction methods perform strongly on generic benchmarks, but rendered appearance may not translate into metrically and agronomically useful geometry in crop fields. We introduce UAV3DCrop, a public benchmark of repeated multi-angle, millimeter-resolution unmanned aerial vehicle (UAV) surveys of corn, soybean, wheat, and oat, acquired with one sensor over neighboring fields across three growing seasons. We organize the benchmark into two tracks. Track A evaluates seven scene-optimized Neural Radiance Field (NeRF) and 3D Gaussian Splatting (3DGS) methods on held-out views, photogrammetry-referenced depth, and canopy-height recovery. Track B tests four pretrained feed-forward models on zero-shot camera-pose and geometry estimation. The scene-optimized methods rank differently across the three targets. Splatfacto-big leads on novel-view appearance, while Scaffold-GS leads on depth and achieves canopy-height errors close to those of Splatfacto. Among feed-forward models, Pi3 leads on seven of the eight metrics, yet none reliably recovers metric scale. Repeated acquisitions reveal sensitivities to sequence position and tie-point multiplicity that differ by output type and model. Current methods are therefore not yet interchangeable for agronomic use. The dataset is available at https://link-dev.github.io/UAV3DCrop/.
