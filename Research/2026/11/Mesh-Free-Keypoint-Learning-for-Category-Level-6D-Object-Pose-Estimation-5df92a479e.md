---
title: "Mesh-Free Keypoint Learning for Category-Level 6D Object Pose Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25513"
tags: ["MORSEPose", "6D位姿估计", "无网格关键点"]
---

# Mesh-Free Keypoint Learning for Category-Level 6D Object Pose Estimation

提出MORSEPose，用位姿与尺寸标注构造监督包络替代表面距离选点，实现类别级6D位姿估计。

[阅读原文](https://arxiv.org/abs/2611.25513)

## 内容

arXiv:2611.25513v1 Announce Type: new
Abstract: Category-level 6D pose estimation relates partial RGB-D observations of unseen instances to a canonical frame shared across a category. Object-aware reconstruction helps adaptive keypoints retain the geometry of the visible surface. Common reconstruction targets select observed points by their distance to a registered instance surface. We present MORSEPose, which derives this support directly from standard pose and metric-size annotations. We map observed 3D points to normalized object coordinates and retain those inside a tolerancedilated pose-and-size envelope. This construction is consistent across camera frames and metric scales. When the annotated extent bounds the object surface, the envelope conservatively contains the support of a conventional surface-distance selector. We integrate this target with multi-level RGB-D features, adaptive keypoints, and learnable category context. Experiments on REAL275 and HouseCat6D show that the envelope closely matches surface-based supervision at both point and task levels, remains stable under boundary perturbations and viewpoint changes, and supports competitive category-level pose accuracy across benchmarks.
