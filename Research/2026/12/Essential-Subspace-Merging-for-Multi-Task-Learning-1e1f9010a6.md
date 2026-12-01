---
title: "Essential Subspace Merging for Multi-Task Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.19164"
tags: ["ESM++", "模型合并", "低秩专家"]
---

# Essential Subspace Merging for Multi-Task Learning

提出本质子空间分解与合并ESM/ESM++，按输出偏移特征值加权并正交化任务因子，性能匹配或超越静态基线。

[阅读原文](https://arxiv.org/abs/2606.19164)

## 内容

arXiv:2606.19164v5 Announce Type: replace-cross
Abstract: Model merging combines models fine-tuned from a shared checkpoint into a single model without joint retraining, but task updates can interfere. We find that the output shifts induced by task updates concentrate in a few dominant directions, whereas low-energy directions can accumulate across tasks and impair performance. We call the span of these dominant directions the essential subspace. Essential Subspace Decomposition (ESD) identifies this subspace using activation shifts from unlabeled proxy inputs and projects each task update onto its leading directions. Building on ESD, Essential Subspace Merging (ESM) weights retained directions according to their output-shift eigenvalues and orthogonalizes the task factors to form a static merged model. ESM++ extends ESM with low-rank task-specific residual experts selected at inference through prototype-based routing. Experiments across diverse task sets and model scales show that ESM matches or exceeds the evaluated static baselines, while ESM++ further improves on ESM with modest inference overhead. Code is available at https://github.com/kiddo127/ESM.
