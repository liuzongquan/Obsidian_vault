---
title: "WAMderer: Spatially Grounded World-Action Model for Coherent Traversals"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04359"
tags: ["WAMderer", "世界动作模型", "相机轨迹"]
---

# WAMderer: Spatially Grounded World-Action Model for Coherent Traversals

WAMderer用图像对齐相机射线token联合建模相机运动与观测，加深度辅助分支提升穿越视频动作一致性。

[阅读原文](https://arxiv.org/abs/2612.04359)

## 内容

arXiv:2612.04359v1 Announce Type: new
Abstract: Imagining traversals from sparse egocentric observations and a goal image requires predicting where to move and what to see. Yet joint generation can produce camera trajectories that disagree with viewpoint changes in the video. We introduce WAMderer, a spatially grounded world-action generation framework that jointly models camera motion and visual observations using image-aligned camera-ray tokens and shared spatiotemporal positional encoding. To capture 3D scene structure, we further introduce an auxiliary depth branch predicting depth from shared features. We incorporate goal-relative supervision to encourage movement toward the destination, and develop a geometry-guided residual consistency loss to promote coherent visual predictions across viewpoints. We construct a CARLA traversal dataset with aligned RGB, depth, and camera poses, and evaluate video-action coherence by comparing predicted trajectories with motion recovered from generated videos. Experiments on synthetic and unseen real-world benchmarks demonstrate superior performance across most metrics. Our code will be publicly released.
