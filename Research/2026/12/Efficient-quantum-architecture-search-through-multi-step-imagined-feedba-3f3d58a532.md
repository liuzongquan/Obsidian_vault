---
title: "Efficient quantum architecture search through multi-step imagined feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.29491"
tags: ["DreamQAS", "量子架构搜索", "模型强化学习"]
---

# Efficient quantum architecture search through multi-step imagined feedback

提出基于模型的强化学习量子架构搜索DreamQAS，用集成预测模拟VQE反馈，达到同等精度所需VQE优化减少1.5-3.4倍。

[阅读原文](https://arxiv.org/abs/2607.29491)

## 内容

arXiv:2607.29491v3 Announce Type: replace-cross
Abstract: Quantum circuit architecture strongly influences the accuracy of variational quantum algorithms. Reinforcement-learning-based quantum architecture search (RL-QAS) builds circuits one gate at a time. Adding a legal gate determines the next circuit exactly, but evaluating its energy requires a costly variational quantum eigensolver (VQE) optimization. Here we introduce DreamQAS, a model-based reinforcement learning framework that learns from past VQE evaluations. DreamQAS applies the exact rules for adding gates and uses an ensemble to predict feedback at each step, allowing the policy to practise multi-step circuit construction without a new VQE optimization at every imagined step. Ensemble disagreement flags uncertain predictions, and selected circuits are verified by VQE. Across five molecular benchmarks, a matched counterpart without imagined training requires 1.5 to 3.4 times as many VQE optimizations as DreamQAS to reach the same task-specific energy-error targets. DreamQAS also achieves the lowest mean energy error among the compared RL-QAS methods on all five tasks under matched training-episode budgets. Controlled comparisons on two LiH tasks favour exact circuit transitions over learned transitions and show that predicted feedback is more effective for multi-step policy training than for the direct circuit selection schemes tested.
