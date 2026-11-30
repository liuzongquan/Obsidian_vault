---
title: "Value-Guided Adaptive Action Chunking for Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.10044"
tags: ["ACH", "动作分块", "强化学习"]
---

# Value-Guided Adaptive Action Chunking for Reinforcement Learning

提出自适应动作分块ACH，按状态价值动态选择块长，并提升VLA模型表现。

[阅读原文](https://arxiv.org/abs/2605.10044)

## 内容

arXiv:2605.10044v2 Announce Type: replace-cross
Abstract: Action chunking emerged as a pivotal technique in imitation learning, enabling policies to predict cohesive action sequences rather than single actions. Recently, this approach has expanded to reinforcement learning (RL), enhancing behavioral consistency and reducing bootstrapping errors in value function estimation. However, existing methods rely on a fixed chunk length, creating a performance bottleneck as the optimal length varies across states and tasks. In this paper, we propose Adaptive Action CHunking (ACH), a novel offline-to-online RL algorithm that dynamically modulates chunk length during both training and inference. For each state, ACH takes the action value of each candidate chunk length as its optimality criterion. We estimate the action values of all candidate chunk lengths simultaneously in a single forward pass by employing a causal Transformer-based value function. Based on these values, the agent adaptively selects the most effective chunk length for the current state. Evaluated on 34 challenging tasks, ACH outperforms fixed-length baselines in most environments, demonstrating enhanced learning efficiency. Moreover, ACH improves the performance of vision-language-action (VLA) models, demonstrating its applicability to large-scale models.
