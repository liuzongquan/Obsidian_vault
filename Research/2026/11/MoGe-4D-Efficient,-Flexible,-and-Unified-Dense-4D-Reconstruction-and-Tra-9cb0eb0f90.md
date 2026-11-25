---
title: "MoGe-4D: Efficient, Flexible, and Unified Dense 4D Reconstruction and Tracking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32198"
tags: ["MoGe-4D", "稠密4D重建", "RigIDTrack"]
---

# MoGe-4D: Efficient, Flexible, and Unified Dense 4D Reconstruction and Tracking

MoGe-4D以前馈方式统一几何与运动预测，实现稠密4D重建与跟踪，并构建RigIDTrack数据管线。

[阅读原文](https://arxiv.org/abs/2611.32198)

## 内容

arXiv:2611.32198v1 Announce Type: new
Abstract: Reconstructing dynamic scenes from RGB video requires reasoning about both 3D geometry and motion across viewpoints, yet existing methods either split reconstruction and tracking into fragmented pipelines or face prohibitive dense spatiotemporal decoding costs. We introduce MoGe-4D, a feed-forward framework that unifies geometry and motion prediction via ordered queries of paired allocentric and egocentric dynamic point maps. Each query maps source pixels to a target time simultaneously in both camera frames, resolving relative camera pose in closed form while flexibly serving depth, dynamic registration, and dense 3D tracking. For efficient dense querying, MoGe-4D decouples scene modeling from query decoding: a high-capacity context encoder caches coarse global spatiotemporal features once, while a lightweight query encoder rapidly decodes dense point maps at flexible resolutions. Furthermore, as supervising dense 4D queries demands continuous 3D correspondences whose raw trajectory storage is prohibitive, we introduce RigIDTrack, a synthetic data pipeline and dataset that compresses surface dynamics into rigidity-regularized affine bodies, recovering exact arbitrary-frame 3D trajectories with $\sim15\%$ storage overhead over RGB-D video. Across diverse benchmarks, MoGe-4D achieves state-of-the-art dense 3D tracking, matches dedicated 3D foundation models in reconstruction, and runs substantially faster than prior 4D baselines.
