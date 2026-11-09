---
title: "Iterative Gumbel Planning for Continuous Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02236"
tags: ["IGP", "Gumbel规划", "连续控制"]
---

# Iterative Gumbel Planning for Continuous Control

提出迭代Gumbel规划IGP，用逐维分类策略与Gumbel Top-K搜索消除连续控制中的投影误差，在DMControl等达SOTA。

[阅读原文](https://arxiv.org/abs/2611.02236)

## 内容

arXiv:2611.02236v2 Announce Type: replace-cross
Abstract: Search-based planning remains a powerful policy improvement paradigm in reinforcement learning, driving milestone successes in discrete domains. However, extending this paradigm to continuous control exposes a structural mismatch: search evaluates a finite set of action candidates, whereas continuous RL typically relies on Gaussian policies. We show that winner-action distillation into a continuous Gaussian induces a \textit{projection error} and a stepwise variance-expanding gradient tendency when the selected action is sufficiently far from the current mean. Empirically, this tendency is associated with elevated terminal variance and a return gap on the evaluated tasks. To address this, we propose \textbf{Iterative Gumbel Planning (IGP)}. By adopting a per-dimension factorized categorical policy, IGP naturally aligns the policy support with the search candidates, eliminating the projection error and reducing the residual approximation to a bounded discretization error. To bypass the combinatorial explosion of high-dimensional discrete action spaces, IGP pairs Gumbel Top-$K$ candidate sampling with an MPPI-style multi-round iterative search to refine the policy at each state. Empirically, IGP achieves state-of-the-art aggregate performance and sample efficiency on DMControl and HumanoidBench. Furthermore, it produces more stable action sequences with lower temporal variance, demonstrating its practical potential for real-world robotic deployment.
