---
title: "TrackWAM: Learning Predictive Dynamics for Embodied Visual Tracking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39292"
tags: ["TrackWAM", "视觉跟踪", "世界模型"]
---

# TrackWAM: Learning Predictive Dynamics for Embodied Visual Tracking

结合空间监督与预测条件控制的具身视觉跟踪，Unitree Go2上成功率80%、延迟100.2ms。

[阅读原文](https://arxiv.org/abs/2611.39292)

## 内容

arXiv:2611.39292v1 Announce Type: cross
Abstract: Embodied visual tracking requires a robot to follow a moving target from egocentric observations. Visually similar distractors and occlusions create perceptual ambiguity, while uncertainty in target motion complicates planning. Inference latency further limits how quickly the robot can adapt. We propose TrackWAM, a lightweight tracking framework that combines spatial supervision with prediction-conditioned control. Its Track Perceiver Blocks fuse the target template with visual history to form target-conditioned spatiotemporal representations. The World Expert combines these representations with current and predicted visual features to estimate the target's current and future spatial states. The Action Expert uses both states and their latent representations to generate a short robot trajectory. We also introduce ForkTrack-Bench, a benchmark with controlled target-distractor appearance similarity and alternative target trajectories that branch from shared observation-action histories. TrackWAM achieves state-of-the-art performance on both EVT-Bench and ForkTrack-Bench, with lower inference latency than all evaluated open-source MLLM-based baselines. On the Unitree Go2 robot, TrackWAM achieves an overall success rate of 80.0% and an average inference latency of 100.2 ms across indoor layouts, outdoor walkways, and crowded scenes. Code and dataset are available on our project page.
