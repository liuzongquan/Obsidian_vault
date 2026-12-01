---
title: "Amortizing Object-Trajectory Tracking with a Differentiable Contact World Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39343"
tags: ["ObjMimic", "接触世界模型", "轨迹模仿"]
---

# Amortizing Object-Trajectory Tracking with a Differentiable Contact World Model

用可微接触斑世界模型摊销物体轨迹模仿策略学习，跟踪成功率78.2%，模拟器步数少12.7倍。

[阅读原文](https://arxiv.org/abs/2611.39343)

## 内容

arXiv:2611.39343v1 Announce Type: cross
Abstract: Teaching a robot arm a large library of contact-rich skills typically requires repeated model-free reinforcement learning, whose cost grows with every new task. We cast manipulation as object-trajectory imitation, where a single policy must make an object follow a target 6-DoF trajectory, and ask whether one differentiable world model can amortize policy learning across tens of thousands of such trajectories. We introduce ObjMimic, whose contact-patch world model operates on partial point clouds and couples contacts through friction-cone-constrained impulses. A learned reliability gate controls analytic policy gradients near contact transitions, without requiring a differentiable simulator. Trajectories are drawn from a procedural generator with controlled contact regimes and from 6-DoF object motions recovered from human-object interaction videos. On these trajectories, ObjMimic reaches 78.2% tracking success and matches a fixed target success rate with 12.7 times fewer simulator steps than PPO in the same simulator, and its training cost grows far more slowly with the number of trajectories than that of PPO, rising mainly with the number of distinct contact regimes. The resulting policy tracks trajectories of unseen objects and transfers to a real arm.
