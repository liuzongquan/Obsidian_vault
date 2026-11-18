---
title: "Amortizing Scaling Law Construction Costs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.05016"
tags: ["Scaling Law", "贝叶斯优化", "算力节省"]
---

# Amortizing Scaling Law Construction Costs

将Scaling Law数据采集建模为贝叶斯优化并加入代理模拟评估，节省10-100倍算力。

[阅读原文](https://arxiv.org/abs/2609.05016)

## 内容

arXiv:2609.05016v2 Announce Type: replace-cross
Abstract: Scaling laws guide the design choices for training large foundation models, but deriving them involves training an exhaustive grid over hyperparameters, token budgets, and parameter counts, which is computationally expensive. Fitting a scaling law, however, only requires the best-loss frontier across compute scales, discarding most of the trained configurations. We propose a framework for efficient scaling law construction that formulates data collection as a Bayesian optimization problem, and introduce metrics for comparing scaling law fitting methods under constrained compute budgets. We find that progressively expanding the compute budget during acquisition, mirroring the compute-ordered evaluation of configurations in practice, substantially improves recovery efficiency. Augmenting the observed configurations with surrogate-fantasized evaluations then recovers the broader experimental grid, allowing accurate scaling law fitting without training every configuration. Together, these can closely match scaling law fits over a full dense grid at computational savings of up to $10\text{--}100\times$.
