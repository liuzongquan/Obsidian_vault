---
title: "Beyond a Single Human Demonstration: Learning from Scored Trajectory Alternatives for End-to-End Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27515"
tags: ["DriveSTA", "端到端驾驶", "轨迹评分"]
---

# Beyond a Single Human Demonstration: Learning from Scored Trajectory Alternatives for End-to-End Driving

提出DriveSTA，用平滑变形生成带评分的备选轨迹来监督提案生成与残差细化，NAVSIM上排名第一并将规划延迟降低73%。

[阅读原文](https://arxiv.org/abs/2611.27515)

## 内容

arXiv:2611.27515v1 Announce Type: new
Abstract: Human driving logs record only one trajectory per scene, leaving other feasible driving choices without explicit trajectory targets or quality labels. This limits supervision for end-to-end planners that generate and refine multiple candidate trajectories. Meanwhile, conditioning refinement on a large vision-language model adds substantial online inference cost. We propose DriveSTA, which extends autoregressive proposal generation and proposal-conditioned residual flow refinement with scored trajectory alternatives. For each training scene, we generate alternatives offline through smooth deformations of the recorded trajectory and evaluate their simulated execution against logged traffic. Diverse, high-quality alternatives supervise distinct proposals and define residual targets for quality-guided denoising, while candidates spanning the full score range train a scorer to assess driving quality. A shared joint-embedding predictive architecture (JEPA), adapted through masked video-feature prediction, encodes observed frames once and provides temporal context for both refinement and scoring. On NAVSIM v1 Navtest, DriveSTA ranks first among the compared planners trained on NAVSIM data alone. With expanded training data, DriveSTA-Scale achieves state-of-the-art results among the compared methods on Navtest and closed-loop HUGSIM, while reducing mean planner forward-pass latency by 73% relative to ChainFlow-VLA in matched evaluations.
