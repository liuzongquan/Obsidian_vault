---
title: "Trajectory Evaluation via Rollout-Free World Model for End-to-end Autonomous Driving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05072"
tags: ["RFWorld", "轨迹评估", "端到端驾驶"]
---

# Trajectory Evaluation via Rollout-Free World Model for End-to-end Autonomous Driving

不用逐步推演未来场景的共享场景记忆评估器，在NAVSIM与Bench2Drive上达最优并大幅降算力。

[阅读原文](https://arxiv.org/abs/2611.05072)

## 内容

arXiv:2611.05072v1 Announce Type: cross
Abstract: Although existing candidate trajectory evaluators have substantially improved end-to-end planning accuracy, their underlying mechanism remains suboptimal. Model-based evaluators typically make scoring future-aware by explicitly predicting candidate-conditioned future states over the planning horizon, which we term rollout. However, rollout incurs high inference cost and accumulates prediction errors. We argue that planning does not require reconstructing a full future scene for each candidate, but only future-relevant information for reliable comparison. We therefore propose RFWorld, a Rollout-Free World model for end-to-end trajectory evaluation. RFWorld constructs a shared scene memory and shapes it into a future-readable representation via lightweight training-time temporal readout with semantic supervision, keeping training overhead low. At inference time, candidate trajectories directly query the shared memory via sparse spatial readout for scoring, reducing computation by roughly the planning horizon times the number of candidate trajectories, while avoiding recursive rollout errors. Experiments on NAVSIM and Bench2Drive show that RFWorld learns a more planning-aligned world representation and achieves state-of-the-art performance.
