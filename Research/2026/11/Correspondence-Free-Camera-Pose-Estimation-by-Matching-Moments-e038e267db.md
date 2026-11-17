---
title: "Correspondence-Free Camera Pose Estimation by Matching Moments"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20797"
tags: ["MomentPnP", "无对应位姿估计", "图像矩"]
---

# Correspondence-Free Camera Pose Estimation by Matching Moments

用四阶以内十四置换不变矩匹配求解盲PnP，中位旋转误差比最佳学习基线低5-170倍。

[阅读原文](https://arxiv.org/abs/2611.20797)

## 内容

arXiv:2611.20797v1 Announce Type: new
Abstract: The blind perspective-$n$-point (PnP) problem is to estimate the pose of a calibrated camera from 2D and 3D point sets with unknown correspondences. We show that, for complete, noiseless observations, fourteen permutation-invariant image moments up to order four identify a fixed camera pose for almost every 3D point set containing at least twenty points. Our learning-free method, MomentPnP, matches these moments between the observed 2D points and the projected 3D points to initialize a camera pose without correspondences and refines the pose and correspondence weights using expectation--maximization. Across the test sets of three benchmarks, our method reduces median rotation error by $5$--$170\times$ relative to the best learned baseline, both with and without outliers. We recover accurate poses even with as many outliers as inliers. On dense ETH3D scans, pose accuracy improves as the point sets grow, even as individual correspondences become harder to resolve.
