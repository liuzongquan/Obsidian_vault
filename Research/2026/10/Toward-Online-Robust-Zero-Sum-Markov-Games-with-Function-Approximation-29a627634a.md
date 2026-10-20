---
title: "Toward Online Robust Zero-Sum Markov Games with Function Approximation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26286"
tags: ["鲁棒强化学习", "零和马尔可夫博弈", "函数逼近"]
---

# Toward Online Robust Zero-Sum Markov Games with Function Approximation

提出乐观对偶鲁棒贝尔曼框架，为带函数逼近的在线鲁棒零和马尔可夫博弈给出遗憾分解与理论界。

[阅读原文](https://arxiv.org/abs/2610.26286)

## 内容

arXiv:2610.26286v1 Announce Type: cross
Abstract: Online robust zero-sum Markov games pose a coupled operator-learning and game-solving problem: from nominal interaction data, the learner must recover a worst-case minimax Bellman operator while maintaining strategic coverage and controlling stage-game approximation error. Existing robust reinforcement-learning theory does not yet provide such an operator-learning perspective beyond specialized multi-agent settings. We develop an optimistic dual robust Bellman framework that combines dual robust Bellman fitting, optimistic minimax planning, backward-validated confidence sets, and exploiter-mix data collection. Our analysis is organized around the robust Bellman residuals induced by the candidate value class and yields a regret reduction that separates exploration complexity, robust operator-estimation error, stage-game solution error, and misspecification. Under explicit interpretable assumptions, we obtain conditional theorem interfaces for general and projected function approximation, together with closed results in several structured regimes, including tabular, epochwise cross-fit linear, self-normalized pure-online linear / finite-rank kernel, and projected RKHS truncation. Small-scale numerical experiments illustrate robustness calibration, strategic coverage, and the return-gap trade-off predicted by the framework.
