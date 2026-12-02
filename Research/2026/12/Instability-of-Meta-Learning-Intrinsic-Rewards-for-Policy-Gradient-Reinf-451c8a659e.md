---
title: "Instability of Meta-Learning Intrinsic Rewards for Policy Gradient Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00694"
tags: ["LIRPG", "内在奖励", "策略梯度"]
---

# Instability of Meta-Learning Intrinsic Rewards for Policy Gradient Reinforcement Learning

分析高维域元学习内在奖励的不稳定性，发现解耦策略与价值优化可缓解。

[阅读原文](https://arxiv.org/abs/2612.00694)

## 内容

arXiv:2612.00694v1 Announce Type: cross
Abstract: Meta-learned intrinsic rewards are a powerful tool for shaping policy learning in reinforcement learning, particularly when extrinsic rewards are sparse, delayed, or unavailable. Learning Intrinsic Rewards for Policy Gradient (LIRPG) RL methods introduced this paradigm and serves as the foundation on which subsequent meta-learned intrinsic reward methods are built. While LIRPG and LIRPG-based methods have shown strong results in low-dimensional domains, their behavior in high-dimensional domains, where the policy and value networks use a shared encoder, remains poorly understood. In this work, we analyze meta-learned intrinsic rewards in high-dimensional domains and uncover a consistent failure mode, particularly when training with intrinsic rewards alone, where performance collapses to near-random behavior. We identify the root cause as dense, non-stationary intrinsic rewards inducing large and high-variance value losses that dominate shared encoder updates, suppressing policy learning. We further demonstrate that decoupling policy and value optimization, using existing phasic policy gradient methods, is one simple and effective approach to addressing this issue.
