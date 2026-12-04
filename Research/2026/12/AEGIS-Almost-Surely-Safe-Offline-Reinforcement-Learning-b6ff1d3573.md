---
title: "AEGIS: Almost Surely Safe Offline Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04716"
tags: ["AEGIS", "离线RL", "几乎必然安全"]
---

# AEGIS: Almost Surely Safe Offline Reinforcement Learning

提出几乎必然安全的离线强化学习框架AEGIS，用可行性评论家引导扩散策略，单一策略可适配多种约束预算。

[阅读原文](https://arxiv.org/abs/2612.04716)

## 内容

arXiv:2612.04716v1 Announce Type: cross
Abstract: Ensuring safety guarantees in offline reinforcement learning remains challenging, especially when safety constraints must hold almost surely. Moreover, as pre-specifying a single safety budget (constraint threshold) is often challenging, it is desirable to learn a foundation policy that can be deployed across a broad range of budgets. We introduce AEGIS (Almost-sure Epigraph-Guided Implicit Safety), a safe offline RL framework that can guide diffusion policy training via critics that account for almost-sure constraints across various feasible budgets. AEGIS characterizes the feasible set of initial state-budget pairs as the epigraph of a feasibility critic updated via the worst-case backup. Building on the proposed characterization, we extend implicit Q-learning (IQL) to train both feasibility and reward critics. We use these critics to bias a diffusion policy toward high-value feasible actions. Consequently, AEGIS turns diffusion from a generative prior into a safety-aware controller, enabling a single general policy to respect various budgets without further tuning. Empirical results on the DSRL benchmark and humanoid locomotion tasks show that AEGIS achieves high feasibility with competitive returns, generalizing across feasible constraint thresholds.
