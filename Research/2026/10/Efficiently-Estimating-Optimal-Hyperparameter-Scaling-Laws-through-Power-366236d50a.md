---
title: "Efficiently Estimating Optimal Hyperparameter Scaling Laws through Power-Law Entropy Search"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.01431"
tags: ["PLES", "超参数缩放律", "贝叶斯优化"]
---

# Efficiently Estimating Optimal Hyperparameter Scaling Laws through Power-Law Entropy Search

提出Power-Law Entropy Search，以多保真贝叶斯优化减少缩放律不确定性，算力不到网格搜索十分之一。

[阅读原文](https://arxiv.org/abs/2609.01431)

## 内容

arXiv:2609.01431v3 Announce Type: replace-cross
Abstract: Optimal hyperparameter scaling laws describe how the best hyperparameters for large language model (LLM) training change with model and data scale, enabling practitioners to predict optimal configurations at production scales without expensive large-scale tuning. However, estimating these scaling laws conventionally requires exhaustive grid searches over thousands of training runs, consuming enormous computational resources. We introduce Power-Law Entropy Search (PLES), a computational cost-aware acquisition function built on multi-fidelity Bayesian optimization that efficiently estimates optimal hyperparameter scaling laws through adaptive experimentation. A key innovation in PLES is that it searches for candidates that reduce the overall uncertainty of a scaling law estimate, instead of optimizing a single objective function. At each iteration, PLES selects the candidate configuration that maximally reduces the uncertainty of the scaling law estimates per unit computational cost, naturally favoring informative small-scale experiments. We evaluate PLES on synthetic benchmarks, surrogate models fitted to real LLM training data, and actual LLM pre-training runs. Across all settings, PLES converges to accurate optimal hyperparameter scaling laws using less than one-tenth of the computational budget required by conventional grid search and other baselines.
