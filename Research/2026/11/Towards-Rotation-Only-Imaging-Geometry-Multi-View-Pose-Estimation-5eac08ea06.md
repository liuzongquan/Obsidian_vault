---
title: "Towards Rotation-Only Imaging Geometry: Multi-View Pose Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11770"
tags: ["GRAM", "旋转平均", "多视图位姿"]
---

# Towards Rotation-Only Imaging Geometry: Multi-View Pose Estimation

提出仅旋转成像几何，联合匹配估计全局旋转并扩展多视图重投影误差优化。

[阅读原文](https://arxiv.org/abs/2611.11770)

## 内容

arXiv:2611.11770v1 Announce Type: new
Abstract: Global structure-from-motion (SfM) commonly refines relative poses on individual image pairs and then estimates global rotations by rotation averaging. Pairwise refinement does not explicitly combine feature-level constraints with multi-view consistency during rotation initialization. We introduce Global Rotations from Aggregated Matches (GRAM), which estimates global rotations directly from initial relative rotations and inlier matches by minimizing edge-wise rotation-only algebraic residuals. GRAM replaces two-view relative-pose optimization and rotation averaging with a single stage. We further extend rotation- only imaging geometry to multiple views and develop Multi-view Optimization with Rotation-only Reprojection Error (MORE) for nonlinear global rotation refinement. Analytical Rotation-guided Translation (ART) derives locally scaled triplet translations from Linear Global Translation (LiGT) constraints and recovers global translations using weighted least squares. Synthetic and real-world experiments demonstrate the accuracy, robustness, and efficiency of the proposed methods.
