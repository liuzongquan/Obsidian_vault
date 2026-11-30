---
title: "Metric 4D Modeling for Embodied Perception"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35119"
tags: ["SCALE4D", "4D重建", "度量几何"]
---

# Metric 4D Modeling for Embodied Perception

提出SCALE4D前馈模型，从单目或多视图视频预测度量3D几何与轨迹，支持相机条件与自训练。

[阅读原文](https://arxiv.org/abs/2611.35119)

## 内容

arXiv:2611.35119v1 Announce Type: new
Abstract: Metric 3D geometry and motion are essential for embodied reasoning. Yet existing feedforward 4D models underuse synchronized views and calibrated cameras available to embodied systems. We introduce SCALE4D, a unified feedforward model that predicts metric 3D geometry and trajectories from single- or multiview videos, with optional camera conditioning. A shared point-query representation integrates spatiotemporal attention and cross-view fusion, while metric camera positional encoding incorporates calibrated geometry without compromising physical scale. Geometry-preserving scale augmentation encourages the model to use camera baselines for metric prediction. Beyond supervised learning, SCALE4D's flexible camera conditioning enables asymmetric self-training, where stronger camera-conditioned predictions supervise RGB-only inference on unlabeled videos. Across egocentric and robotic benchmarks, SCALE4D achieves strong metric tracking and depth without ground-truth scale alignment. We further demonstrate zero-shot generalization to larger numbers of views, with performance continuing to improve beyond the maximum of three views seen during training.
