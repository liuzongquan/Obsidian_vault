---
title: "Beyond Expected Value: PPO with Distributional Critics for Systematic Conservation Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32948"
tags: ["PPO", "分布评论家", "保护规划"]
---

# Beyond Expected Value: PPO with Distributional Critics for Systematic Conservation Planning

用PPO配合隐式分位数网络替换CAPTAIN的进化策略与标量评论家，在新西兰海洋数据上以更低训练成本达到或超过原方法效果。

[阅读原文](https://arxiv.org/abs/2611.32948)

## 内容

arXiv:2611.32948v1 Announce Type: new
Abstract: Systematic conservation planning must allocate limited protection budgets sequentially under ecological and climatic uncertainty. Static tools cannot adapt as conditions change, and policies optimised only for expected outcomes can fail on the worst-case trajectories climate change makes increasingly likely. CAPTAIN was the first framework to cast this as sequential reinforcement learning, but its gradient-free Evolution Strategies (ES) optimiser lacks per-timestep credit assignment. We replace ES with Proximal Policy Optimisation (PPO) via a Plackett-Luce solution to CAPTAIN's non-differentiable action space, and replace its scalar critic with an Implicit Quantile Network (IQN) modelling the full return distribution. A matched-granularity comparison shows decision granularity, not the optimiser, drives most of the ecological gain, so the real contribution is training efficiency and extensibility to risk-sensitive objectives. On a New Zealand marine dataset, it matches or exceeds ES's outcomes at a fraction of the training cost, offering a template for future work ES's black-box design could not support
