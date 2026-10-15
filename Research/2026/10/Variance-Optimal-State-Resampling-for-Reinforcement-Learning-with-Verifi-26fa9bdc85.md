---
title: "Variance-Optimal State Resampling for Reinforcement Learning with Verifiable Rewards"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15888"
tags: ["VSR", "状态重采样", "GRPO"]
---

# Variance-Optimal State Resampling for Reinforcement Learning with Verifiable Rewards

提出方差驱动的状态重采样VSR，作为GRPO的插件式改进，在数学推理与长时程智能体任务上以更少token超越GRPO与GiGPO。

[阅读原文](https://arxiv.org/abs/2610.15888)

## 内容

arXiv:2610.15888v1 Announce Type: cross
Abstract: Reinforcement learning with verifiable rewards spends much of its rollout budget on states that yield no learning signal. We recast this as a question about the sampling distribution itself: under a fixed rollout budget, which distribution over states minimizes the variance of the policy-gradient estimator? The answer admits a closed-form Neyman allocation, $\mu\_{\mathrm{var}}^\pi(s) \propto d^\pi(s)\,\sigma\_\pi(s)$, which connects naturally to GRPO's group-relative advantage and induces an emergent reverse curriculum as the policy improves, with no externally imposed schedule. Building on this principle, we propose VSR (Variance-driven State Resampling), a plug-in modification to GRPO using a prefix replay buffer and a zero-cost variance proxy. On mathematical reasoning benchmarks and long-horizon agentic tasks (Sokoban, BabyAI), VSR outperforms GRPO and GiGPO on most benchmarks with fewer generated tokens per update.
