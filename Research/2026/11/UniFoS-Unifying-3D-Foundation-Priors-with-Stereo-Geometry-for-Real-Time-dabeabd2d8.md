---
title: "UniFoS: Unifying 3D Foundation Priors with Stereo Geometry for Real-Time Human Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37087"
tags: ["UniFoS", "人体高斯泼溅", "立体几何"]
---

# UniFoS: Unifying 3D Foundation Priors with Stereo Geometry for Real-Time Human Gaussian Splatting

提出UniFoS，融合3D基础模型先验与立体几何，实现校准和非校准设置下实时人体高斯泼溅。

[阅读原文](https://arxiv.org/abs/2611.37087)

## 内容

arXiv:2611.37087v1 Announce Type: new
Abstract: Human novel view synthesis places coupled demands on geometric fidelity, cross-view consistency, and rendering efficiency. Feed-forward Gaussian Splatting has shown strong potential for this task by avoiding per-scene optimization, yet existing stereo-based methods rely heavily on accurate camera calibration and often degrade in occluded or weakly textured regions. As a recent breakthrough, 3D foundation models provide strong global geometric priors and support pose-free reconstruction. However, the predicted depths typically lack fine details and cross-view consistency, while the predicted cameras violate strict epipolar alignment. In this paper, we propose UniFoS, a feed-forward framework that unifies 3D foundation priors with stereo geometry for real-time human Gaussian Splatting at 2K resolution under both calibrated and uncalibrated settings. UniFoS first leverages a frozen 3D foundation model to obtain coarse depths and camera predictions, optionally conditioned on input camera poses. A lightweight iterative depth refinement module then complements the foundation initialization with explicit stereo constraints, converting globally plausible but overly smooth predictions into detail-preserving and view-consistent geometry. For the uncalibrated setting, we further propose a camera self-correction strategy to improve epipolar consistency without ground-truth camera supervision. Finally, a lightweight high-resolution Gaussian rendering module predicts pixel-aligned Gaussian maps for photorealistic rendering. Extensive experiments on synthetic and real-world upper-body human data demonstrate the leading performance of UniFoS on both camera settings. We develop an immersive display system to further validate the potential of UniFoS in human novel view synthesis applications, achieving 30 FPS and 15 FPS rendering at 2K resolution in calibrated and uncalibrated settings, respectively.
