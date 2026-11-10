---
title: "Breaking the Grid: Distance-Guided Reinforcement Learning in Large Discrete Action Spaces"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.08616"
tags: ["DGRL", "离散动作空间", "强化学习"]
---

# Breaking the Grid: Distance-Guided Reinforcement Learning in Large Discrete Action Spaces

提出距离引导强化学习DGRL，用采样动态邻域与距离更新处理多达10^36动作空间。

[阅读原文](https://arxiv.org/abs/2602.08616)

## 内容

arXiv:2602.08616v3 Announce Type: replace-cross
Abstract: Reinforcement Learning (RL) is increasingly applied to large-scale decision-making problems like logistics, scheduling, and recommender systems, but existing algorithms struggle with the curse of dimensionality in such large discrete action spaces. We propose Distance-Guided Reinforcement Learning (DGRL), combining Sampled Dynamic Neighborhoods and Distance-Based Updates to enable efficient RL in problems with up to $10^{36}$ actions. Unlike prior methods, DGRL performs stochastic volumetric exploration and transforms policy optimization into a stable regression task, decoupling gradient variance from action space cardinality. On structured tasks, DGRL provably guarantees local value improvement. DGRL naturally handles action spaces without regular semantic structure and hybrid continuous-discrete action spaces. We demonstrate performance improvements of up to 66% against state-of-the-art benchmarks across regularly and irregularly structured environments, while simultaneously improving convergence speed and computational complexity.
