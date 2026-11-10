---
title: "SHIN: Scalable Hierarchy for INcremental 3D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10652"
tags: ["SHIN", "增量3DGS", "可伸缩表示"]
---

# SHIN: Scalable Hierarchy for INcremental 3D Gaussian Splatting

提出SHIN可扩展3DGS层次，以基础层加增强层支持多码率表示并在PSNR-尺寸效率上领先。

[阅读原文](https://arxiv.org/abs/2611.10652)

## 内容

arXiv:2611.10652v1 Announce Type: new
Abstract: 3D Gaussian Splatting (3DGS) provides high-quality real-time novel-view synthesis, but deployment budgets vary across devices and network conditions. Most compact methods target one operating point, so another budget requires a separate representation. SHIN is a scalable 3DGS hierarchy with a reusable Base and additive enhancement layers, so each higher-quality operating point extends rather than replaces the decoded representation. Constructing this hierarchy requires deciding which Gaussians each stage adds and how much spherical-harmonic (SH) appearance each retains, because these choices remain fixed in later prefixes. SHIN derives one shared Gaussian order from multi-scale position-scale sensitivity and divides each stage budget between adding Gaussians and retaining SH bands using calibrated gradient-based scores per byte. Lightweight opacity updates adjust compositing while transmitted geometry and SH coefficients remain unchanged. Across three benchmarks, SHIN progressively improves one cumulative representation and achieves the best PSNR-size efficiency in every overlapping comparison with the multi-rate and progressive baselines.
