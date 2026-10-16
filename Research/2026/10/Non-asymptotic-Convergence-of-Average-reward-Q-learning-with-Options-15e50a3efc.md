---
title: "Non-asymptotic Convergence of Average-reward Q-learning with Options"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20347"
tags: ["Q-learning", "平均奖励", "收敛性"]
---

# Non-asymptotic Convergence of Average-reward Q-learning with Options

首次给出平均奖励option Q-learning在inter-与intra-option设置下的均值平方收敛保证。

[阅读原文](https://arxiv.org/abs/2610.20347)

## 内容

arXiv:2610.20347v1 Announce Type: cross
Abstract: We study the finite-sample convergence of Q-learning algorithms for the average-reward formulation of Reinforcement Learning (RL) with options. While options allow temporarily extended and hierarchical actions, the average-reward formulation incorporates continual tasks beyond discounted and episodic RL. We establish the first $\tilde{O}(1/\text{iterations})$ convergence guarantees, in the mean-square sense, for average-reward option Q-learning algorithms in both the inter- and intra-option settings. First, we prove that both inter- and intra-option Bellman operators satisfy multi-step span contractions under unichain assumptions. Then, we propose synchronous estimators of these multi-step option Bellman operators leading to two variants of option Q-learning. Finally, we extend the stochastic approximation framework to prove convergence rates of these two algorithms under the minimal assumptions used in the literature.
