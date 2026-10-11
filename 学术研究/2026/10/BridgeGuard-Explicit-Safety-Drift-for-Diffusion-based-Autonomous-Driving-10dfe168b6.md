---
title: "BridgeGuard: Explicit Safety Drift for Diffusion-based Autonomous Driving"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11483"
tags: ["BridgeGuard", "扩散规划", "自动驾驶安全"]
---

# BridgeGuard: Explicit Safety Drift for Diffusion-based Autonomous Driving

提出BridgeGuard安全约束扩散规划，在Bench2Drive上提升驾驶分数与任务成功率。

[阅读原文](https://arxiv.org/abs/2610.11483)

## 内容

arXiv:2610.11483v1 Announce Type: new
Abstract: Diffusion-based driving planners capture diverse behaviors but can generate unsafe trajectories under distribution shift. We propose BridgeGuard, a safety-constrained diffusion planning method that progressively strengthens a constraint term during denoising to drive intermediate trajectories toward a scene-dependent safety domain. Corrections operate in a low-dimensional curve space, promoting geometric coherence. A learned module, DistanceFieldNet, predicts a time-dependent distance field from bird's-eye-view features. Value and spatial-gradient supervision at queries sampled beyond expert trajectories teaches this field about both safe and unsafe regions. The learned field supplies the constraint term through safety injection while the pretrained perception backbone and planner remain frozen. We further establish sufficient conditions for terminal safety in an idealized continuous-time bridge. On Bench2Drive, BridgeGuard improves driving score/success rate from 87.99/74.99% to 90.88/76.36% for BridgeDrive and from 80.79/58.18% to 90.46/74.09% for $\text{DiffusionDrive}^{\text{geo}}$, demonstrating cross-model generalization.
