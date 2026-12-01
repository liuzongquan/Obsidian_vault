---
title: "Minimax Optimality for Factored Optimal-Transport Distributionally-Robust Policy Learning in Contextual Bandits"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38654"
tags: ["分布鲁棒", "最优传输", "上下文赌博机"]
---

# Minimax Optimality for Factored Optimal-Transport Distributionally-Robust Policy Learning in Contextual Bandits

为上下文与奖励同时漂移的分解式OT-DRO策略学习给出悲观学习器与匹配的极小极大下界。

[阅读原文](https://arxiv.org/abs/2611.38654)

## 内容

arXiv:2611.38654v1 Announce Type: cross
Abstract: Offline contextual-bandit policies may be deployed under simultaneous shifts in the context distribution and reward laws. We study policy learning for a factored distributionally robust optimization (DRO) objective that models these shifts through separate ambiguity sets. Optimal transport (OT) ambiguity sets are particularly suitable for this purpose, allowing the transport cost to encode application-specific severity of a shift. We develop a pessimistic OT-DRO learner based on sharp confidence bounds for robust rewards and analyze context estimation using a distribution-dependent concentration bound. Requiring knowledge of neither the behavior policy nor the context distribution, our learner achieves a regret of order $D C\_{\rm rob}^\star \sqrt{\log(|\mathcal X||\mathcal A|/\delta)/n}$. Our robust optimal-policy coverage coefficient $C\_{\rm rob}^\star$ is a natural generalization of the single-policy coverage coefficient in prior non-robust pessimism work, capturing the additional statistical difficulty caused by worst-case context shift. A matching lower bound shows that this rate, including its dependence on $C\_{\rm rob}^\star$, is minimax-optimal up to constants.
