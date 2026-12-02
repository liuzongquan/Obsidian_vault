---
title: "Metrically Biased, Visually Consistent: The Error Structure of Depth-Lifted Dynamic Points in Monocular-Inertial SLAM"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01853"
tags: ["单目惯性SLAM", "深度误差", "动态点"]
---

# Metrically Biased, Visually Consistent: The Error Structure of Depth-Lifted Dynamic Points in Monocular-Inertial SLAM

分析用学习式单目深度提升动态点时SLAM的误差结构，指出图像一致不等于度量准确，短间隔差分可抵消部分误差。

[阅读原文](https://arxiv.org/abs/2612.01853)

## 内容

arXiv:2612.01853v1 Announce Type: cross
Abstract: Monocular-inertial SLAM cannot triangulate independently moving points without additional motion or metric constraints, so dynamic points lifted into 3D must obtain their depth from another source. We study the error introduced when learned metric monocular depth is used for this purpose.Across six dynamic-SLAM sequences, pedestrian points achieve 0.7-2.2px median reprojection residual while remaining 0.31-0.80 m from ground-truth. We show that the two-keyframe shared translation model carries a one-parameter gauge family for exact shared-translation solutions: scaling endpoint depths changes the metric configuration, including the shared translation, while preserving all image bearings. Across two metric-depth models, direct error decomposition shows an evident error component shared by points on the same pedestrian at each keyframe. Shuffled-correspondence controls reveal additional temporal dependence in the remaining point-specific error. Consequently, spatial averaging provides little suppression, whereas short-interval differencing cancels a substantial part of the error, including for the full 3D displacement.Finally, a controlled GT-reference experiment shows that calibrating depth against the static SLAM map transfers metric error from that reference into pedestrian depth. These results distinguish image consistency from metric accuracy and show how the representation and metric reference used by a dynamic-object frontend determine the propagation of monocular-depth error.
