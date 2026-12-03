---
title: "VIStream: Visual-Inertial Fusion with Streaming 3D Model for Robust Tracking and Dense Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04142"
tags: ["VIStream", "视觉惯性", "稠密重建"]
---

# VIStream: Visual-Inertial Fusion with Streaming 3D Model for Robust Tracking and Dense Reconstruction

提出VIStream紧耦合流式3D模型与视觉惯性估计，实现鲁棒位姿估计和实时米制稠密重建，ATE降低13%-32%。

[阅读原文](https://arxiv.org/abs/2612.04142)

## 内容

arXiv:2612.04142v1 Announce Type: cross
Abstract: Streaming 3D models enable online dense reconstruction, but accumulated pose drift and inconsistent scale limit their reliability in robotics. Visual-inertial estimators provide metric motion information yet remain vulnerable to degraded visual observations. We present VIStream, a tightly coupled system that combines a streaming 3D model with a visual-inertial estimator for robust pose estimation and real-time metric-scale dense reconstruction. VIStream incorporates a feature-free visual-inertial initialization method that robustly and reliably estimates the minimal set of initial states from predicted geometry and inertial measurements within short observation windows. During streaming estimation, we introduce model-derived factors that tightly fuse model predictions with sensory measurements within a unified graph optimization framework. To accommodate drift and scale variation in model predictions, we propose model adaptation parameters comprising shared geometric alignment and per-frame depth-scale. A hybrid keyframe architecture and asynchronous CPU-GPU execution enable real-time estimation alongside streaming model inference. Extensive experiments across indoor and outdoor environments, varied motion regimes, and visually degraded conditions demonstrate accurate odometry, robust tracking, and finely detailed metric reconstruction. Compared with baselines, VIStream reduces ATE by 13% on Oxford Spires and mean relative translation error by 32% on KITTI-360. It also significantly improves dense reconstruction quality on the Oxford Spires dataset, increasing the F1 score at a 10 cm from 0.16 to 0.45. On UMA-VI, VIStream achieves the highest success rate under visually degraded conditions. More visualization results and source code will be made available on our project page: https://rcl-robotics.github.io/VIStream/.
