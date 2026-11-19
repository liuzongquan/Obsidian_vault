---
title: "MINT: Meeting-time Indicators for Truncation in Multi-Step Off-Policy RL"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24413"
tags: ["MINT", "离策略RL", "截断"]
---

# MINT: Meeting-time Indicators for Truncation in Multi-Step Off-Policy RL

提出MINT用二值相遇指示替代逐步迹系数乘积控制截断，在MuJoCo、Atari 100k等任务上优于多步基线且无需逐任务调参。

[阅读原文](https://arxiv.org/abs/2611.24413)

## 内容

arXiv:2611.24413v1 Announce Type: cross
Abstract: Many multi-step off-policy temporal-difference methods handle policy mismatch through products of per-step trace coefficients, leading to a trade-off between variance control and long-horizon signal. The maximum trace length consequently becomes a sensitive hyperparameter. We propose MINT (Meeting-time INdicators for Truncation), which replaces these products with a binary stopping indicator: one until coupled behavior and target trajectories first meet, zero thereafter. At the true value function, the indicator's idempotence yields a variance bound governed by meeting-time survival. For practical implementation, a single sampled action provides a model-free surrogate for the stopping rule, requiring no transition model or mixing-time estimate. We derive separate sufficient conditions for contraction of the state-coupled operator and its practical surrogate under fixed-policy evaluation. On MuJoCo and DeepMind Control tasks, MINT outperforms the reported multi-step baselines; the main MuJoCo comparison uses a common cap without per-task cap-length tuning. We also demonstrate the effectiveness of MINT on Atari 100k, RWRL, and OGBench experiments; MINT adapts the backup horizon to reduce target variability relative to long fixed-horizon backups across tasks and dynamics.
