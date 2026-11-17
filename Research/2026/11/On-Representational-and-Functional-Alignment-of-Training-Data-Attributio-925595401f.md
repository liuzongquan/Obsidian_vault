---
title: "On Representational and Functional Alignment of Training Data Attribution Methods for Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19286"
tags: ["训练数据归因", "表示对齐", "功能对齐"]
---

# On Representational and Functional Alignment of Training Data Attribution Methods for Language Models

论文提出直接比较训练数据归因方法的框架，从功能对齐、表示对齐和跨方法可预测性三方面评估。

[阅读原文](https://arxiv.org/abs/2611.19286)

## 内容

arXiv:2611.19286v1 Announce Type: new
Abstract: Existing approaches to training data attribution derive influence estimates from different sources of information, including gradients, model-internal states, and surface-level similarity. However, comparisons between attribution methods remain incomplete, often relying on indirect evaluations through downstream task performance. In this work, we introduce a framework for directly comparing methods along three dimensions: functional alignment, which measures correlation between full attribution vectors; representational alignment, which captures structural similarity of the representations underlying attribution; and cross-method predictability, which evaluates agreement on local pairwise ranking decisions. We observe strong representational and moderate functional alignment within paradigms. Alignment across paradigms is low and task-dependent, yet stable across models. Our results suggest that the similar downstream performance observed across paradigms in prior work can be attributed to agreement on the relative importance of documents, rather than to agreement on rankings of the full training data.
