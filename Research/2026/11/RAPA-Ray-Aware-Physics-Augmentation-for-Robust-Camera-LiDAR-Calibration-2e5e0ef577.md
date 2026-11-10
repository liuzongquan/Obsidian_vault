---
title: "RAPA: Ray-Aware Physics Augmentation for Robust Camera-LiDAR Calibration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12129"
tags: ["RAPA", "相机-LiDAR标定", "物理增强"]
---

# RAPA: Ray-Aware Physics Augmentation for Robust Camera-LiDAR Calibration

提出射线感知物理增强RAPA，用圆柱LiDAR反射率图检测棋盘格以支持相机-LiDAR标定。

[阅读原文](https://arxiv.org/abs/2611.12129)

## 内容

arXiv:2611.12129v1 Announce Type: new
Abstract: Camera-LiDAR calibration is essential for reliable perception in robotic and autonomous systems. Most target-based calibration methods rely on checkerboard observations, but accurate checkerboard feature extraction from LiDAR point clouds remains challenging due to measurement sparsity. Existing approaches either require manual annotation of 3D corners or depend on geometric feature extraction methods, both of which can become unreliable when checkerboard features are insufficiently observed. In this paper, we formulate checkerboard localization as a 2D detection problem using cylindrical LiDAR reflectivity images. To overcome the limited availability of labeled training data, we propose ray-aware physics augmentation (RAPA), which generates diverse synthetic samples from a single checkerboard observation. The generated data are used to improve detector robustness and generalization under varying sensing conditions. Across four independently captured indoor and outdoor locations, the proposed synthetic augmentation exceeds the strongest evaluated image-space augmentation baseline by 16.1-43.1 percentage points in mAP@0.5. Compared with training-free target-based methods on 242 observations, RAPA yields the largest number of valid target localizations, with 96.4% of its returned detections yielding valid target poses. These reliable localizations support downstream camera-LiDAR calibration across all four evaluated locations. Overall, RAPA addresses a key bottleneck in target-based calibration by enabling automated LiDAR-side target localization with only a single annotated target observation.
