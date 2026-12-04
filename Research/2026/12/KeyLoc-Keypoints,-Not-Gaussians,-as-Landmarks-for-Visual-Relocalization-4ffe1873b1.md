---
title: "KeyLoc: Keypoints, Not Gaussians, as Landmarks for Visual Relocalization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05821"
tags: ["KeyLoc", "视觉重定位", "关键点"]
---

# KeyLoc: Keypoints, Not Gaussians, as Landmarks for Visual Relocalization

提出KeyLoc用训练视图关键点而非高斯中心构建地标，粗定位媲美粗到细重定位。

[阅读原文](https://arxiv.org/abs/2612.05821)

## 内容

arXiv:2612.05821v1 Announce Type: new
Abstract: Visual relocalization methods based on 3D Gaussian Splatting have recently gained attention, achieving promising results. State-of-the-art methods typically adopt a coarse-to-fine pipeline, where the coarse stage initializes the camera pose by matching query keypoints to Gaussian landmarks. Since refinement can hardly recover from poor initialization, this stage is critical. However, our in-depth investigation identifies three limitations of Gaussian landmarks. First, placement: Gaussian centers may not coincide with the 3D points observed by image keypoints, introducing spatial offsets. Second, descriptors: aggregating features across multiple views with inconsistent appearances can reduce landmark discriminability. Third, coverage: fixed landmark budgets and scoring criteria may exclude useful keypoints. To address these limitations, we introduce KeyLoc, a coarse-only framework that constructs landmarks directly from training-view keypoints rather than Gaussian centers. At query time, it estimates camera poses through keypoint--landmark matching, without map rendering. Experiments on four datasets show that KeyLoc alone rivals or outperforms full coarse-to-fine pipelines while achieving the lowest inference time.
