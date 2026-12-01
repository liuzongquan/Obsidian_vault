---
title: "Closed-form Action Projection for Constrained World Model Planning in Robotics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38921"
tags: ["CAP", "动作投影", "世界模型规划"]
---

# Closed-form Action Projection for Constrained World Model Planning in Robotics

提出CAP闭式动作投影层，从控制器实时状态构造可行动作集，在接触丰富制造任务中严格满足力约束。

[阅读原文](https://arxiv.org/abs/2611.38921)

## 内容

arXiv:2611.38921v1 Announce Type: cross
Abstract: Physical control systems face hard constraints at every manipulation step, such as strict bounds on contact force and velocity. However, existing reward-driven reinforcement learning struggles to enforce these limits. This challenge is compounded in practice because constraint satisfaction depends not only on the high-level predicted action, but also on the low-level controller's live state during execution. To bridge this gap, we introduce CAP (Closed-form Action Projection), a modular layer that imposes hard, state-dependent action constraints on learned policies and world-model planners. At each control step, CAP derives an admissible action set in closed form from the live controller state and projects the proposed action onto it without any online optimization or a learned constraint model, provably guaranteeing constraint satisfaction. To resolve the geometric ambiguity inherent in pure proprioception, we integrate a world model that processes environmental observations, such as wrist depth, during impedance control. Evaluations on three representative contact-rich manufacturing tasks, peg insertion, gear meshing and nut threading, demonstrate that CAP strictly prevents force limit violations at every step while maintaining high task success rates, achieving significant improvement against the state-of-the-art neural baselines.
