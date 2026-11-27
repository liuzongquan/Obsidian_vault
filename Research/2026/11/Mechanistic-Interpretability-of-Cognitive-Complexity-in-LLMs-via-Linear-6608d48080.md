---
title: "Mechanistic Interpretability of Cognitive Complexity in LLMs via Linear Probing using Bloom's Taxonomy"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.17229"
tags: ["Bloom分类", "线性探针", "可解释性"]
---

# Mechanistic Interpretability of Cognitive Complexity in LLMs via Linear Probing using Bloom's Taxonomy

用Bloom分类学作为层级视角对LLM残差流做线性探针，发现各认知层级信息线性可分且随层数更易分离。

[阅读原文](https://arxiv.org/abs/2602.17229)

## 内容

arXiv:2602.17229v3 Announce Type: replace
Abstract: The black-box nature of Large Language Models necessitates novel evaluation frameworks that transcend surface-level performance metrics. This study investigates the internal neural representations of the levels of complexity using Bloom's Taxonomy as a hierarchical lens. By analyzing high-dimensional activation vectors from different LLMs, we probe whether different Bloom levels, ranging from basic recall (Remember) to abstract synthesis (Create), are linearly separable within the model's residual streams. Our results demonstrate that linear classifiers achieve high accuracy across all Bloom levels, providing evidence that level information is encoded in a linearly accessible subspace of the model's representations. These findings provide evidence that the model organizes representations according to Bloom categories early in the forward pass, with representations becoming increasingly separable across layers.
