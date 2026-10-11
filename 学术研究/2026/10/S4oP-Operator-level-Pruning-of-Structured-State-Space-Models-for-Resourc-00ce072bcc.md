---
title: "S4oP: Operator-level Pruning of Structured State Space Models for Resource-Constrained Devices"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 76
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.18096"
tags: ["S4oP", "结构化剪枝", "状态空间模型"]
---

# S4oP: Operator-level Pruning of Structured State Space Models for Resource-Constrained Devices

首次系统研究SSM算子级结构化剪枝，提出S4oP交错掩码与微调，剪掉70%算子仍多在多数基准保持原性能。

[阅读原文](https://arxiv.org/abs/2606.18096)

## 内容

arXiv:2606.18096v2 Announce Type: replace-cross
Abstract: Structured State Space Models (SSMs), including the S4 and S4D architectures, have recently emerged as powerful alternatives to attention-based models for capturing long-range dependencies in sequential data. Despite their strong empirical performance, deploying these models in time- and resource-constrained settings remains challenging due to their computational and memory demands. In this paper, we propose a novel incremental, operator-level pruning approach for S4- and S4D-based models that significantly reduces inference cost while preserving predictive performance. To the best of our knowledge, this is the first work to systematically investigate structured operator pruning for SSMs. Our method progressively prunes model operators by interleaving structured masking with fine-tuning, while jointly monitoring accuracy and inference latency. We implement this approach within a unified training and evaluation framework that enables systematic exploration of efficiency-accuracy trade-offs. Experiments across multiple benchmark datasets show that pruning up to 70% of the model operators preserves the performance of the original models in most cases, while substantially reducing inference latency. These results demonstrate that structured operator pruning is an effective and previously unexplored strategy for improving the efficiency of SSMs and facilitate their deployment in practical, resource-constrained scenarios.
