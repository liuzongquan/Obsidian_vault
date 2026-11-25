---
title: "ST-SfM: Spatio-Temporal Structure-from-Motion for Initialising 4D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32231"
tags: ["ST-SfM", "4D高斯", "时空初始化"]
---

# ST-SfM: Spatio-Temporal Structure-from-Motion for Initialising 4D Gaussian Splatting

ST-SfM对多相机同步视频做稀疏时空SfM，产出含时间的4D点云用于初始化4D高斯泼溅。

[阅读原文](https://arxiv.org/abs/2611.32231)

## 内容

arXiv:2611.32231v1 Announce Type: new
Abstract: Dynamic Gaussian splatting is usually initialised either with random points or with a structure-from-motion (SfM) cloud of the first frame. Neither says anything about what moves, where and when. We introduce ST-SfM, a sparse spatio-temporal SfM for synchronised, calibrated multi-camera video that splits the scene into two branches. Static structure is detected once per camera on a temporal-median image, gated for temporal stability and matched along epi-polar lines. Motion is detected as space-time interest points (STIPs) in the video volume, described with HOG3D and matched only between candidates that agree both epipolarly and in time. Union-find tracks that refuse inconsistent merges are triangulated with RANSAC over all view pairs, giving static 3D points and dynamic 4D points (x, y, z, t) with sub-frame times. We use ST-SfM derived sparse 4D cloud to initialise 4D Gaussian splatting. In comparison with random initialisation on N3DV scenes we get improvements in PSNR, SSIM and LPIPS.
