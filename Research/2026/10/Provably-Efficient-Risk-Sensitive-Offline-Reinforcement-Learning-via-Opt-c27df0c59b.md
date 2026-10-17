---
title: "Provably Efficient Risk-Sensitive Offline Reinforcement Learning via Optimized Certainty Equivalents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21870"
tags: ["离线RL", "风险敏感", "OCE"]
---

# Provably Efficient Risk-Sensitive Offline Reinforcement Learning via Optimized Certainty Equivalents

用优化确定性等价类研究离线风险敏感RL，为动态与静态OCE给出悲观值迭代算法及上下界。

[阅读原文](https://arxiv.org/abs/2610.21870)

## 内容

arXiv:2610.21870v1 Announce Type: cross
Abstract: Risk-sensitive reinforcement learning (RL) addresses decision-making under uncertainty and adverse outcomes. Learning risk-sensitive policies from fixed datasets is important when additional interaction with the environment is costly. Existing work on risk-sensitive RL focuses on online settings or specific risk measures, leaving a general theoretical understanding of its offline setting underdeveloped. In this work, we investigate efficient offline risk-sensitive RL using the optimized certainty equivalent (OCE), a general class of risk measures. We consider two formulations: dynamic-OCE RL, which applies OCE recursively at each step, and static-OCE RL, which applies a single OCE to the cumulative rewards. Under the tabular setting, we develop pessimistic value-iteration algorithms for both formulations and establish tight sublinear suboptimality bounds, explicitly capturing how risk sensitivity, encoded by utility functions, affects learning difficulty. Moreover, we establish minimax suboptimality lower bounds to characterize the problem's fundamental limits. To handle large state spaces, we further develop pessimistic least-squares value-iteration algorithms that incorporate the general OCE risk criterion into linear function approximation. We establish utility-dependent sublinear guarantees with explicit dependence on the feature dimension $d$. To our knowledge, we provide the first offline algorithms along with the first upper and lower suboptimality bounds for both dynamic- and static-OCE RL.
