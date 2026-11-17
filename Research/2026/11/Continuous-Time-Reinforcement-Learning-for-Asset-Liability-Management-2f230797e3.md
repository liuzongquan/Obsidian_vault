---
title: "Continuous-Time Reinforcement Learning for Asset-Liability Management"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.23280"
tags: ["ALM", "连续时间RL", "资产配置"]
---

# Continuous-Time Reinforcement Learning for Asset-Liability Management

用连续时间线性二次强化学习做资产负债管理，在200个随机市场情景上平均回报领先对比策略。

[阅读原文](https://arxiv.org/abs/2509.23280)

## 内容

arXiv:2509.23280v2 Announce Type: replace-cross
Abstract: This paper proposes a novel approach for Asset-Liability Management (ALM) by employing continuous-time Reinforcement Learning (RL) with a linear-quadratic (LQ) formulation that incorporates both interim and terminal objectives. We develop a model-free, policy gradient-based soft actor-critic algorithm tailored to ALM for dynamically synchronizing assets and liabilities. To ensure an effective balance between exploration and exploitation with minimal tuning, we introduce adaptive exploration for the actor and scheduled exploration for the critic. Our empirical study evaluates this approach against two enhanced traditional financial strategies, a model-based continuous-time RL method, and three state-of-the-art RL algorithms. Evaluated across 200 randomized market scenarios, our method achieves higher average rewards than all alternative strategies, with rapid initial gains and sustained superior performance. The outperformance stems not from complex neural networks or improved parameter estimation, but from directly learning the optimal ALM strategy without learning the environment.
