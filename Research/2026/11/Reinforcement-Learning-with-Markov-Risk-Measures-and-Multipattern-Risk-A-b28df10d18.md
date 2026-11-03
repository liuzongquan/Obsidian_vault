---
title: "Reinforcement Learning with Markov Risk Measures and Multipattern Risk Approximation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.00654"
tags: ["风险度量", "Q学习", "遗憾界"]
---

# Reinforcement Learning with Markov Risk Measures and Multipattern Risk Approximation

引入小批量马尔可夫相干风险度量与多模式Q学习，给出高概率遗憾界并在指派问题上验证。

[阅读原文](https://arxiv.org/abs/2605.00654)

## 内容

arXiv:2605.00654v2 Announce Type: replace-cross
Abstract: For a risk-averse finite-horizon Markov Decision Process, we introduce a special class of Markov coherent risk measures, called mini-batch measures. We also define the class of multipattern risk-averse problems that reduce to linear MDPs in the risk-neutral case. We use both concepts in a feature-based $Q$-learning method with multipattern $Q$-factor approximation and we prove a high-probability regret bound of $\widetilde{\mathcal{O}}\big(d^{3/2}HN^{H-1}\sqrt{K}\big)$, where $d$ is the number of features, $H$ is the horizon, $N\ge2$ is the mini-batch size, $K$ is the number of episodes, and $\widetilde{\mathcal{O}}$ hides logarithmic factors. We also propose an economical version of the $Q$-learning method that streamlines the policy evaluation (backward) step. The theoretical results are illustrated on a stochastic assignment problem and a short-horizon multi-armed bandit problem.
