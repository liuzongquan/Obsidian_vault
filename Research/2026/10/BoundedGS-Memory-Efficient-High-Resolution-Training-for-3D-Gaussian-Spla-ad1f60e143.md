---
title: "BoundedGS: Memory-Efficient High-Resolution Training for 3D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34233"
tags: ["BoundedGS", "3D高斯", "显存优化"]
---

# BoundedGS: Memory-Efficient High-Resolution Training for 3D Gaussian Splatting

分离光栅化与投影反向并限制活跃工作集，5K户外场景训练渲染显存从9.97降至1.76GiB。

[阅读原文](https://arxiv.org/abs/2610.34233)

## 内容

arXiv:2610.34233v1 Announce Type: new
Abstract: High-resolution 3D Gaussian Splatting training increases pixel and Gaussian-tile intersection counts, expanding rasterization caches that coexist with projection and gradient state at peak memory. A complete-view update aggregates gradients across the view; each region's forward and backward caches can be released after its contribution is collected. BoundedGS separates rasterization and projection backward passes and bounds the active local rasterization working set according to its measured load. Candidate-indexed projection and compact gradient storage address the view-level peaks exposed by this change, while CPU-assisted structure rebuilding and bounded image supply manage resources outside rendering. In a resolution sweep at a fixed count of about 6M Gaussians, the measured rendering working set stays within 1.073-1.077 GiB from 1K to 16K; at 11K, a warm pass takes 19.79 seconds versus 21.76 for full-frame execution. Across five native 5K outdoor scenes, full training reduces the mean rendering working set from 9.97 to 1.76 GiB (82.3%), retains similar reconstruction quality, and shortens training time from 36.7 to 33.9 minutes.
Project page: https://xiaobin2001.github.io/BoundedGS-Web/
