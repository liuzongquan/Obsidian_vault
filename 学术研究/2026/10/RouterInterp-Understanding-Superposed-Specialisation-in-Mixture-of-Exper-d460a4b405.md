---
title: "RouterInterp: Understanding Superposed Specialisation in Mixture of Experts Routing"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 82
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11775"
tags: ["RouterInterp", "MoE路由", "专家特化"]
---

# RouterInterp: Understanding Superposed Specialisation in Mixture of Experts Routing

提出RouterInterp解释MoE专家路由，基于叠加特化假设，在gpt-oss-20b上检测精度较token统计法提升约65%。

[阅读原文](https://arxiv.org/abs/2610.11775)

## 内容

arXiv:2610.11775v1 Announce Type: new
Abstract: Sparse Mixture of Experts (MoE) models scale more efficiently than dense models by routing tokens to modular expert networks that are only active for processing a fraction of tokens. A leading hypothesis for the performance of MoE models is that each expert specialises in a single, coherent domain. However, interpretability efforts that assume this hypothesis have generally been unsuccessful. We propose and present evidence for an alternative account that we call the Superposed Specialisation Hypothesis (SSH): experts specialise in a disjoint union of fine-grained features rather than one broad domain. Leveraging the SSH, we introduce RouterInterp, a method for interpreting expert routing that identifies Sparse Autoencoder features most predictive of routing decisions and produces unified natural language explanations. On gpt-oss-20b, RouterInterp explains expert routing with ${\sim}65\%$ higher detection accuracy than prior token statistics based methods. This work provides a scalable method for generating more accurate explanations of expert routing and increases our understanding of a previously uninterpretable component of foundation models.
