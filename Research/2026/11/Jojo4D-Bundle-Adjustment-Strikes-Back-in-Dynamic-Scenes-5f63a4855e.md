---
title: "Jojo4D: Bundle Adjustment Strikes Back in Dynamic Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37946"
tags: ["Jojo4D", "捆绑调整", "动态重建"]
---

# Jojo4D: Bundle Adjustment Strikes Back in Dynamic Scenes

提出Jojo4D，用鲁棒捆绑调整联合优化相机内参位姿与稀疏几何，仅需两个未标定相机即可重建动态场景。

[阅读原文](https://arxiv.org/abs/2611.37946)

## 内容

arXiv:2611.37946v1 Announce Type: new
Abstract: Accurate 4D reconstruction from a few cameras offers a flexible way to reconstruct dynamic scenes for spatial measurement and robotic interaction. Cameras may be stationary, moving, or mixed, with unknown calibration, making joint recovery of camera parameters and evolving scene geometry in a shared coordinate frame essential. Recent feed-forward models make dense reconstruction from dynamic multi-camera video increasingly accessible, but plausible predictions alone do not ensure geometric consistency. Optimization-based methods further refine dynamic multi-camera reconstructions, yet substantial errors remain in camera estimation and scene geometry. We introduce Jojo4D, a robust framework for reconstructing dynamic scenes from as few as two synchronized, uncalibrated cameras. Starting from feed-forward estimates, Jojo4D jointly refines camera intrinsics, poses, and sparse geometry through robust bundle adjustment on tracks built from dense matches. These tracks exploit complementary constraints: synchronized views constrain static and moving surfaces alike, while stationary points connect observations across time. With the refined cameras fixed, we triangulate reliable anchors and align feed-forward point maps to them, extending reconstruction into regions without reliable matches. To assess both camera recovery and dense reconstruction, we establish a unified benchmark under a common protocol across seven real and synthetic datasets with varying camera counts and motion. Jojo4D substantially reduces camera estimation errors and delivers higher average dense-reconstruction F1 scores than feed-forward and optimization-based baselines. Project page available at https://ethz-vlg.github.io/jojo4d/.
