---
title: "CtRoFlow: Monocular Camera-to-Robot Pose Estimation via Conditioned 3D Flow Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.21086"
tags: ["CtRoFlow", "机器人位姿", "流匹配"]
---

# CtRoFlow: Monocular Camera-to-Robot Pose Estimation via Conditioned 3D Flow Matching

CtRoFlow用条件3D流匹配从单目图像估计相机到机器人位姿，跨机器人场景优于现有方法。

[阅读原文](https://arxiv.org/abs/2610.21086)

## 内容

arXiv:2610.21086v2 Announce Type: replace
Abstract: Camera-to-robot pose estimation from a monocular image is significant for vision-based robot navigation and control. Existing camera-to-robot pose estimation methods either rely on time-consuming iterative rendering, PnP based on predicted 2D keypoints with limited robustness or 3D registration which suffers from monocular scale ambiguity and complex training configuration. In this work, we propose CtRoFlow, a flow matching-based framework for camera-to-robot pose estimation. From the predicted 2D heatmaps, we propose a Keypoint-centered Feature Extractor (KFE) to obtain positional features along with contextual representations from keypoints-centered multi-scale patches. Moreover, we introduce Graph-guided Condition Generator (GCG), which generates condition for flow matching based on correlation among keypoints. Besides, we introduce Bone Length Loss and Ray-based Loss for decoupled training and scale consistency, with joint-wise weighting to mitigate varied prediction difficulty across joints. The proposed method outperforms state-of-the-art methods for pose estimation across different types of robots with multiple cameras, as well as for zero-shot cross-scene robot pose estimation. Code will be available upon acceptance.
