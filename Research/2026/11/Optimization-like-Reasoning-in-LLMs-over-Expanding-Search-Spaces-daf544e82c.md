---
title: "Optimization-like Reasoning in LLMs over Expanding Search Spaces"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.05464"
tags: ["OPT*", "优化推理", "搜索空间"]
---

# Optimization-like Reasoning in LLMs over Expanding Search Spaces

提出OPT*优化式任务族，研究LLM在扩展搜索空间中的逐步优化推理与训练方法。

[阅读原文](https://arxiv.org/abs/2606.05464)

## 内容

arXiv:2606.05464v2 Announce Type: replace
Abstract: Verifiable reward training has improved mathematical and coding reasoning, but these domains capture only part of step-by-step decision making. Many real-world tasks require finding a high-value feasible plan among many valid alternatives. We introduce OPT\*, a scalable family of optimization-style tasks for training and evaluating LLM step-by-step optimization-like reasoning along a complexity axis: each task provides a feasibility checker and evaluator, while a complexity parameter expands the search space without requiring new human labels. This motivates studying these tasks in two regimes: (i) solver-guided online policy optimization, which uses a solver as a value oracle for partial states and applies rank-based reward shaping to reinforce better next steps, and (ii) search-based offline RL when such solvers are unavailable. Theoretically, we relate success in large search spaces to the information a reasoner extracts per unit of search budget. Empirically, we ablate the ingredients that make search efficient on OPT\* and show that training on OPT\* improves step-by-step optimization-like reasoning.
