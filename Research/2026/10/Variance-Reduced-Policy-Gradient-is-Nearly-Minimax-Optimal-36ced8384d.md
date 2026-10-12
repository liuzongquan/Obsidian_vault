---
title: "Variance-Reduced Policy Gradient is Nearly Minimax-Optimal"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13692"
tags: ["策略梯度", "方差缩减", "极小极大最优"]
---

# Variance-Reduced Policy Gradient is Nearly Minimax-Optimal

提出无循环方差缩减策略梯度LVR-PG，证明一阶更新下达到O(ε^-2)全局收敛并匹配下界。

[阅读原文](https://arxiv.org/abs/2610.13692)

## 内容

arXiv:2610.13692v1 Announce Type: cross
Abstract: Standard Policy Gradient (PG) algorithms suffer from high estimation variance because they rely on Monte Carlo updates. While off-policy variance reduction mitigates this problem, establishing optimal sample complexity currently requires either restrictive assumptions, such as uniformly bounded importance weights, or impractical second-order operations. In this work, we introduce Loopless Variance-Reduced PG (LVR-PG), a unified theoretical framework that abstracts a class of first-order estimators that integrate recursive updates with defensive importance sampling, including known estimators such as PAGE-PG and STORM-PG. We prove that this algorithmic class achieves $\tilde{\mathcal{O}}(\epsilon^{-2})$ last-iterate global convergence under weak gradient domination for general parametric policies. We establish this guarantee using purely first-order updates, with minimal assumptions and without gradient preconditioners. By extending state-of-the-art lower bounds to continuous parametric policies, we establish an $\Omega(\epsilon^{-2})$ sample complexity limit, confirming our framework is minimax-optimal up to logarithmic factors and horizon terms.
