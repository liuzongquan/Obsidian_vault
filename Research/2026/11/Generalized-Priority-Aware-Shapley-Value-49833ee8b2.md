---
title: "Generalized Priority-Aware Shapley Value"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.15018"
tags: ["Shapley值", "优先图", "LLM集成估值"]
---

# Generalized Priority-Aware Shapley Value

提出定义在任意有向加权优先图上的广义优先感知Shapley值，并在Chatbot Arena循环偏好图上做LLM集成估值。

[阅读原文](https://arxiv.org/abs/2605.15018)

## 内容

arXiv:2605.15018v2 Announce Type: replace-cross
Abstract: Shapley value and its priority-aware extensions are widely used for valuation in machine learning, but existing methods require pairwise priority to be binary and acyclic, a restriction spectacularly violated in real-data examples such as aggregated human preferences and multi-criterion comparisons. We introduce the generalized priority-aware Shapley value (GPASV), a random order value defined on arbitrary directed weighted priority graphs, in which pairwise edges penalize rather than forbid order violations. GPASV covers a range of classical models as boundary cases. We establish GPASV through an axiomatic characterization, develop the associated computational methods, and introduce a priority sweeping diagnostic extending PASV's. We apply GPASV to LLM ensemble valuation on the cyclic Chatbot Arena preference graph, illustrating that priority-aware valuation is not a one-button operation: different balances of pairwise graph priority versus individual soft priority produce substantively different valuations of the same data.
