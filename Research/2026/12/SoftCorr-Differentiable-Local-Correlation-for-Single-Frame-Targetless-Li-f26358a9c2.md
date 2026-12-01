---
title: "SoftCorr: Differentiable Local Correlation for Single-Frame Targetless LiDAR-Camera Calibration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39839"
tags: ["SoftCorr", "LiDAR相机标定", "可微相关"]
---

# SoftCorr: Differentiable Local Correlation for Single-Frame Targetless LiDAR-Camera Calibration

提出SoftCorr用双线性溅射和可分离核实现可微局部相关，将单帧无目标LiDAR相机标定转为下降，KITTI收敛365/400。

[阅读原文](https://arxiv.org/abs/2611.39839)

## 内容

arXiv:2611.39839v1 Announce Type: new
Abstract: Targetless LiDAR-camera calibration from one image and one sweep needs no target, no scene reconstruction, and no training on a dataset's recorded extrinsic. The strongest methods in this setting correlate monocular depth against projected LiDAR range inside image patches. On that fixed partition a point's whole contribution jumps whenever the pose carries it across a patch edge, so the objective is rough, is searched rather than descended, and the search fails as the initialisation worsens. We show that the roughness is a property of the partition, not of the statistic. A local correlation depends on its inputs only through six sufficient statistics per point, and SoftCorr accumulates those continuously, by bilinear splatting and a separable kernel, which places an estimable cell at every pixel and makes the objective differentiable almost everywhere. Calibration becomes descent. With one set of constants fixed on KITTI and carried unchanged to four benchmarks, SoftCorr converges on 365 of 400 single-frame KITTI calibrations against 238 for the closest released prior work re-run on identical frames, and on 310 against 121 from a 22.33-degree start. With the depth network pinned, a controlled decomposition attributes the largest share of the estimator's margin to the derivative itself: on the prior work's own disjoint layout, descending our objective already beats searching it by more than the field then adds. Code is available at https://github.com/yuhyun00/SoftCorr.
