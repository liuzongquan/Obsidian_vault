---
title: "InfantNet: A Large Scale Dataset for Infant Body Pose and Shape Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40467"
tags: ["InfantNet", "婴儿姿态", "3D形状"]
---

# InfantNet: A Large Scale Dataset for Infant Body Pose and Shape Estimation

构建InfantNet婴儿数据集，含10.8万张RGB图像与2D/3D标注，建立婴儿姿态与形状估计基准。

[阅读原文](https://arxiv.org/abs/2610.40467)

## 内容

arXiv:2610.40467v1 Announce Type: new
Abstract: Infant pose and shape estimation is essential for applications in childcare, developmental monitoring, and medical diagnosis. However, existing methods and datasets are largely designed for adults, and direct transfer to infants fails due to substantial differences in body proportions, articulation limits, and frequent self-occlusion. To address this gap, we introduce InfantNet, the largest real-image infant dataset to date, comprising 108,902 RGB images of infants aged 6-18 months. Each image is annotated with 2D keypoints, and a curated subset of 11,642 images additionally includes 3D pose and shape annotations with full SMIL parameters, verified through multi-view rendering and reprojection-error filtering. We use an iterative annotation pipeline to ensure high fidelity across both 2D and 3D labels. InfantNet establishes a large-scale, comprehensive benchmark for infant 2D keypoint detection and 3D pose-and-shape recovery. Baseline experiments demonstrate that state-of-the-art adult pose estimators do not generalize well to infants, whereas fine-tuning on InfantNet yields a consistent improvement. The gains are even more pronounced for 3D pose and shape estimation, where SMIL-based estimation demonstrates robust performance with accuracy comparable to results reported for SMPL-based models. By releasing the InfantNet dataset and benchmark, we provide a vital resource for advancing infant pose analysis and related healthcare applications.
