---
title: "RAPID: Reconstruction Accelerated by Polarization-Informed Depth for 2D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24404"
tags: ["RAPID", "高斯泼溅", "偏振深度"]
---

# RAPID: Reconstruction Accelerated by Polarization-Informed Depth for 2D Gaussian Splatting

提出RAPID几何优先框架，用多视角偏振线索恢复稠密表面先验并初始化定向高斯，优化时间从约21分钟降至4分钟。

[阅读原文](https://arxiv.org/abs/2611.24404)

## 内容

arXiv:2611.24404v1 Announce Type: new
Abstract: Efficient and accurate 3D surface reconstruction from multi-view images remains a fundamental challenge in Gaussian splatting. Many existing methods rely on sparse geometric initialization and iterative densification, resulting in substantial optimization overhead and difficulties in balancing rendering quality and geometric accuracy, particularly in reflective and weakly textured regions. To address these limitations, we propose RAPID, a geometry-first framework that uses multiview polarization cues to recover dense surface priors. We integrate surface normals into depth maps using sparse geometric anchors. These depth maps are then fused across views. Curvature-adaptive sampling and oriented Gaussian initialization then support efficient optimization. Experiments on the PISR dataset demonstrate an approximately \(5\times\) speedup over PhyGaP, which is a state-of-the-art Gaussian-based reconstruction method. RAPID reduces the average optimization time from approximately 21 minutes (PhyGaP) to 4 minutes while maintaining competitive novel-view synthesis quality and mesh reconstruction accuracy. These results demonstrate the effectiveness of RAPID in accelerating Gaussian optimization from polarimetric multi-view inputs.
