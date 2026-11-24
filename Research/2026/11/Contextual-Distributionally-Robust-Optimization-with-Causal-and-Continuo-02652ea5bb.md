---
title: "Contextual Distributionally Robust Optimization with Causal and Continuous Structure"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.11016"
tags: ["Causal-SDRO", "因果结构", "鲁棒优化"]
---

# Contextual Distributionally Robust Optimization with Causal and Continuous Structure

提出因果Sinkhorn散度与Causal-SDRO模型，用软回归森林决策规则求解并给出收敛分析。

[阅读原文](https://arxiv.org/abs/2601.11016)

## 内容

arXiv:2601.11016v4 Announce Type: replace-cross
Abstract: WWe propose a framework for contextual distributionally robust optimization (DRO) that considers the causal and continuous structure of the underlying distribution, and we develop interpretable and tractable decision rules. We first introduce the causal Sinkhorn discrepancy (CSD), an entropy-regularized causal Wasserstein distance that encourages continuous transport plans while preserving causal consistency. We then formulate a contextual DRO model with a CSD-based ambiguity set, termed Causal Sinkhorn DRO (Causal-SDRO), and derive its strong dual reformulation, where the worst-case distribution is characterized as a mixture of Gibbs distributions. To obtain an (infinite-dimensional) optimal policy, we propose a soft regression forest (SRF) decision rule: it preserves the interpretability of classical decision trees while being fully parametric, differentiable, and Lipschitz-smooth, enabling intrinsic interpretation from both global and local perspectives. To solve Causal-SDRO with parametric decision rules, we develop an efficient stochastic compositional gradient algorithm that converges to an $\varepsilon$-stationary point with $\mathcal{O}(\varepsilon^{-4})$ iteration complexity and $\mathcal{O}(\varepsilon^{-5})$ sample complexity. Finally, numerical results on synthetic and real-world datasets demonstrate the superior performance and interpretability of our method.
