---
title: "Retrievable Gradients: Continual Post-Training Without Cumulative Weight Drift"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.15734"
tags: ["ReGrad", "持续后训练", "梯度检索"]
---

# Retrievable Gradients: Continual Post-Training Without Cumulative Weight Drift

提出ReGrad将梯度视为可检索知识单元，用梯度库和双层元学习实现无权重漂移的持续后训练。

[阅读原文](https://arxiv.org/abs/2606.15734)

## 内容

arXiv:2606.15734v2 Announce Type: replace-cross
Abstract: Continual post-training enables models to absorb emerging knowledge after deployment, but repeatedly updating shared parameters can accumulate weight drift, potentially causing catastrophic forgetting and degrading general capabilities. Retrieval-augmented generation avoids such parameter drift, yet often lacks the depth of parametric knowledge integration. In this paper, we propose ReGrad (Retrievable Gradients), a new paradigm that treats gradients as retrievable units of knowledge. ReGrad pre-computes document-specific gradients offline, stores them in an indexed Gradient Bank, and retrieves only query-relevant gradients at inference time for temporary weight adaptation. However, raw language-modeling gradients are optimized for token-level document reconstruction rather than for query-driven knowledge use. We therefore introduce a bi-level meta-learning objective that reshapes document-derived gradients into generalizable adaptation signals for downstream tasks. Experiments across general and domain-specific settings show that \textsc{ReGrad} outperforms CPT and RAG baselines, enabling scalable and reversible parametric knowledge injection without accumulating weight drift.
