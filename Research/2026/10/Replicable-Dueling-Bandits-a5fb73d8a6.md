---
title: "Replicable Dueling Bandits"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20908"
tags: ["对决老虎机", "可复现性", "次线性遗憾"]
---

# Replicable Dueling Bandits

提出首批可复现对决老虎机算法，在多种反馈假设下取得次线性遗憾界。

[阅读原文](https://arxiv.org/abs/2610.20908)

## 内容

arXiv:2610.20908v1 Announce Type: cross
Abstract: Dueling bandits choose each comparison based on earlier noisy outcomes, so two runs on the same preferences can compare different pairs. We study replicable dueling bandits, where two executions with shared internal randomness and independent comparison outcomes must select the same ordered pair in every round with probability at least $1-\rho$. Building on Beat-the-Mean, whose scores change as arms are eliminated and need not rank the best arm highest, we design the first such algorithms with sublinear regret. Under relaxed stochastic transitivity with parameter $\gamma\ge 1$ and the stochastic triangle inequality, we design an algorithm that achieves expected regret $\widetilde{O}(\gamma^8 K^4 H\_{\mathrm{p}}/\rho^2)$, where $H\_{\mathrm{p}}=\sum\_{i=2}^{K}(P\_{1i}-1/2)^{-1}$. Under strong stochastic transitivity, we design an algorithm based on simultaneous elimination that improves the dependence on $K$ and achieves $\widetilde{O}(K^2 H\_{\mathrm{p}}/\rho^2)$ regret. For linear dueling bandits, we design an algorithm that achieves regret $\widetilde{O}(d^3\sqrt{T}/(c\_\mu\rho))$. Experiments on synthetic and language-model preferences show replicability, with sublinear regret.
