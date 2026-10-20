---
title: "Controllable GNN Explanations via Multi-Metric Preference Selection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.32436"
tags: ["GNN解释", "多指标偏好", "解释稳定性"]
---

# Controllable GNN Explanations via Multi-Metric Preference Selection

提出可同时优化保真度、可解释性与稳定性的GNN解释方法，将指标权重作为控制量，在MUTAG等数据集上保真度更高、小预算更快。

[阅读原文](https://arxiv.org/abs/2609.32436)

## 内容

arXiv:2609.32436v2 Announce Type: replace
Abstract: Mechanisms for generating GNN explanations are crucial for building trust and mitigating biases in Graph Neural Networks (GNNs), especially in high-stakes scenarios. Most current methods optimize only for fidelity under the sparsity constraint. However, this discounts the need for interpretable explanations (those that consist of familiar motif patterns) and stable explanations (those that remain unchanged under structural perturbations). We propose a novel approach that optimizes GNN explanations across these metrics, exposing their relative weighing as a control. Experiments on various real-world datasets, including MUTAG, BA-2Motif, BAMultiShapes, and PROTEINS, suggest that our method produces higher-fidelity explanations than a state-of-the-art baseline on MUTAG and PROTEINS across all evaluated budgets, and on BA-2Motif at larger budgets, while being faster in the regime of small explanation budgets. They also indicate that our method produces more stable explanations for the MUTAG and BA-2Motif datasets. We also examine the relationship among different metrics via their induced trade-off surface and explore its dependence on the nature of the motif library.
