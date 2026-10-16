---
title: "OrionMoE-v1.0: A Mixture-of-Experts Foundation Model for Tabular In-Context Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20418"
tags: ["OrionMoE", "表格基础模型", "稀疏专家"]
---

# OrionMoE-v1.0: A Mixture-of-Experts Foundation Model for Tabular In-Context Learning

提出紧凑表格基础模型OrionMoE-Small，结合分布感知表示与数据条件稀疏专家，在小型与高维数据集上表现强劲。

[阅读原文](https://arxiv.org/abs/2610.20418)

## 内容

arXiv:2610.20418v1 Announce Type: cross
Abstract: Tabular foundation models enable in-context learning by predicting unseen observations from a labeled support table without task-specific parameter updates. Despite recent advances, most existing approaches rely on dense architectures that apply the same transformations across features and datasets. We introduce OrionMoE-Small, a compact tabular foundation model that combines distribution-aware representations with dataset-conditioned sparse mixture-of-experts computation. Built on a dual-axis Transformer architecture, OrionMoE-Small selectively activates experts along the feature axis, with routing decisions informed by both individual feature representations and the broader dataset context. This design enables adaptive allocation of computation across heterogeneous tabular problems while retaining a shared computational pathway across tasks. OrionMoE-Small is pretrained entirely on synthetic classification tasks generated from a structured causal prior and performs downstream prediction without gradient-based adaptation. Experiments across multiple tabular benchmarks demonstrate competitive performance against substantially larger foundation models, with particularly strong results on small-context and high-dimensional datasets. Further analysis reveals favorable relative performance under class imbalance and highlights the importance of feature composition.
