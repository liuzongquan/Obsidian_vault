---
title: "FlowCritic: Bridging Value Estimation with Flow Matching in Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.22686"
tags: ["FlowCritic", "价值估计", "流匹配"]
---

# FlowCritic: Bridging Value Estimation with Flow Matching in Reinforcement Learning

FlowCritic用流匹配建模价值分布并采样估计价值，替代确定性回归与离散化分布方法。

[阅读原文](https://arxiv.org/abs/2510.22686)

## 内容

arXiv:2510.22686v2 Announce Type: replace-cross
Abstract: Reliable value estimation serves as the cornerstone of reinforcement learning (RL) by evaluating long-term returns and guiding policy improvement, significantly influencing the convergence speed and final performance. Existing works improve the reliability of value function estimation via multi-critic ensembles and distributional RL, yet the former merely combines multi point estimation without capturing distributional information, whereas the latter relies on discretization or quantile regression, limiting the expressiveness of complex value distributions. Inspired by flow matching's success in generative modeling, we propose a generative paradigm for value estimation, named FlowCritic. Departing from conventional regression for deterministic value prediction, FlowCritic leverages flow matching to model value distributions and generate samples for value estimation.
