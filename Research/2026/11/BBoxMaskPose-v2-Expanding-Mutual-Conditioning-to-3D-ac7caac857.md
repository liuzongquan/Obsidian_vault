---
title: "BBoxMaskPose v2: Expanding Mutual Conditioning to 3D"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.15200"
tags: ["BMPv2", "人体姿态", "OCHuman"]
---

# BBoxMaskPose v2: Expanding Mutual Conditioning to 3D

提出结合概率估计与掩码条件的PMPose及BMPv2，COCO提升1.5AP、OCHuman提升6AP并首破50AP。

[阅读原文](https://arxiv.org/abs/2601.15200)

## 内容

arXiv:2601.15200v2 Announce Type: replace
Abstract: Most 2D human pose estimation benchmarks are nearly saturated, with the exception of crowded scenes. We introduce PMPose, a top-down 2D pose estimator that incorporates the probabilistic formulation and the mask-conditioning. PMPose improves crowded pose estimation without sacrificing performance on standard scenes. Building on this, we present BBoxMaskPose v2 (BMPv2) integrating PMPose and an enhanced SAM-based mask refinement module. BMPv2 surpasses state-of-the-art by 1.5 average precision (AP) points on COCO and 6 AP points on OCHuman, becoming the first method to exceed 50 AP on OCHuman. We demonstrate that BMP's 2D prompting of 3D model improves 3D pose estimation in crowded scenes and that advances in 2D pose quality directly benefit 3D estimation. Results on the new OCHuman-Pose dataset show that multi-person performance is more affected by pose prediction accuracy than by detection. The code, models, and data are available on https://MiraPurkrabek.github.io/BBox-Mask-Pose/.
