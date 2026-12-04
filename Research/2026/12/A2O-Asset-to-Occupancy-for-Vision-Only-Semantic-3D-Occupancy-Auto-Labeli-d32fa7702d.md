---
title: "A2O: Asset-to-Occupancy for Vision-Only Semantic 3D Occupancy Auto-Labeling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05727"
tags: ["A2O", "3D占用", "自动标注"]
---

# A2O: Asset-to-Occupancy for Vision-Only Semantic 3D Occupancy Auto-Labeling

提出A2O利用图生3D模型获取完整物体几何，实现纯视觉语义3D占用自动标注，mIoU领先5.64%。

[阅读原文](https://arxiv.org/abs/2612.05727)

## 内容

arXiv:2612.05727v1 Announce Type: new
Abstract: Vision-only automatic annotation has emerged as a scalable alternative to LiDAR-based manual labeling for 3D semantic occupancy. However, existing methods struggle to recover complete object geometry under occlusion and limited viewpoints, producing incomplete labels for downstream occupancy learning. In this paper, we propose Asset-to-Occupancy (A2O), a novel automatic annotation framework that leverages image-to-3D models to obtain complete object geometry in dynamic driving scenes. Since the generated assets already provide the full shape of each object, the remaining problem is to determine their metric scale and pose in the scene, which we address in a coarse-to-fine manner. Specifically, Surface-Anchored Asset Alignment (SA$^3$) initializes the scale and pose of each asset from the partially observed surface, and Asset-Level Gaussian Optimization (ALGO) refines its pose through image-space supervision and its scale through temporal consistency, preserving the generated shape. Structure-aware Occupancy Splatting (SOS) then voxelizes the aligned assets together with the static scene, giving priority to objects and keeping a thin ground surface. On the Occ3D-nuScenes benchmark, A2O achieves state-of-the-art annotation quality among camera-only methods, outperforming the previous best method by 5.64\% mIoU. Furthermore, an occupancy model trained on A2O-generated labels outperforms its counterpart trained on existing auto-generated labels by 3.74\% mIoU.
