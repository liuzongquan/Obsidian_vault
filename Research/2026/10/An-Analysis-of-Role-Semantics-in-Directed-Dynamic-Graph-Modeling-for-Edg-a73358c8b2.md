---
title: "An Analysis of Role Semantics in Directed Dynamic Graph Modeling for Edge Classification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.23135"
tags: ["动态图", "角色语义", "边分类"]
---

# An Analysis of Role Semantics in Directed Dynamic Graph Modeling for Edge Classification

研究有向动态图边分类中角色语义，提出显式解耦节点功能角色的序列模型框架，在标签预算受限下提升性能并分析源/目标潜在空间分离。

[阅读原文](https://arxiv.org/abs/2602.23135)

## 内容

arXiv:2602.23135v3 Announce Type: replace-cross
Abstract: Edge classification on directed dynamic graphs is critical for understanding evolving user-item interactions and behavioral patterns in recommender systems and social platforms. Existing dynamic graph architectures typically process these interactions using shared parameters for nodes with semantically distinct roles, including source, destination, query, and neighbor. While abundant supervision in tasks such as link prediction provides sufficient gradient signal for models to implicitly deduce role semantics and overcome this conflation, there are often far fewer labels available for edge classification. We hypothesize that in such regimes, the ability of models to implicitly separate roles is restricted, degrading downstream performance. To empirically investigate this relationship, we introduce an experimental framework for sequence-based models that explicitly disentangles functional roles using targeted embeddings and an asymmetric pretraining objective. By providing architectural priors for these roles, the framework serves as an evaluative vehicle to isolate and measure the resulting performance delta across a range of label budgets. Our empirical evaluation demonstrates that this explicit role disentanglement yields substantial and consistent relative performance gains over baselines. Furthermore, representational analyses reveal that the mechanism by which the framework provides these benefits is a bifurcation of source and destination latent spaces that improves linear separability.
