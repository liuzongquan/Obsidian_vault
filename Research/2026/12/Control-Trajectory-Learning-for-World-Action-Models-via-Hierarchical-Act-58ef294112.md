---
title: "Control Trajectory Learning for World Action Models via Hierarchical Action-Structured Predictive Alignment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01879"
tags: ["AsPa", "世界动作模型", "轨迹学习"]
---

# Control Trajectory Learning for World Action Models via Hierarchical Action-Structured Predictive Alignment

按控制通道组织动作token并做分层预测对齐与辅助逆动力学监督，RoboTwin平均成功率94.17%，真实任务表现提升。

[阅读原文](https://arxiv.org/abs/2612.01879)

## 内容

arXiv:2612.01879v1 Announce Type: cross
Abstract: A common design in world action models feeds action chunks into a video generation model for joint denoising, with each action token encoding all control channels at a single timestep. However, this layout mixes control channels within token vectors and spreads their waveforms across the time sequence, leaving channel-specific motion patterns and cross-channel dependencies implicit in mixed timestep representations. We introduce AsPa, a world action model that learns a trajectory-level policy through hierarchical Action-structured Predictive alignment. AsPa structures the action chunk by control channel, encoding each channel's waveform over the full prediction horizon as a single action token. We extend this trajectory structure across multiple levels of temporal detail and use auxiliary inverse dynamics models to provide hierarchical supervision for visual learning. The auxiliary networks predict discrete cosine transform coefficients of structured action trajectories from intermediate video features at multiple layers. Increasing the coefficient budget with network depth provides nested supervision targets, from broad motion trends to finer temporal variations. By combining trajectory-level context within action tokens with coarse-to-fine supervision, AsPa introduces an inductive bias for learning coordinated motion across channels and capturing control-relevant visual dynamics. Experiments show that AsPa achieves an average success rate of 94.17% on RoboTwin and improves manipulation performance on real-world tasks.
