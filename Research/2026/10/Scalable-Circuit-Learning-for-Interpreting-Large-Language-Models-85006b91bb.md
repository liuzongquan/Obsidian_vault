---
title: "Scalable Circuit Learning for Interpreting Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.16939"
tags: ["CircuitLasso", "电路学习", "可解释性"]
---

# Scalable Circuit Learning for Interpreting Large Language Models

提出CircuitLasso基于稀疏线性回归的可扩展电路学习，以更低计算成本匹配干预式方法的结构准确率。

[阅读原文](https://arxiv.org/abs/2606.16939)

## 内容

arXiv:2606.16939v2 Announce Type: replace-cross
Abstract: A prominent research direction in mechanistic interpretability is learning sparse circuits over LLM components to reveal how they jointly produce model behavior. However, raw neurons are polysemantic, making learned circuits hard to interpret. Sparse autoencoder (SAE) features alleviate this, but their high dimensionality makes existing intervention-based circuit learning methods computationally prohibitive. We propose CircuitLasso, a scalable circuit learning approach based on sparse linear regression. CircuitLasso recovers circuits whose structural accuracy matches that of state-of-the-art intervention-based methods on the benchmark data, at a fraction of the computational cost. For interpretability, CircuitLasso efficiently uncovers relationships among SAE features, showing how human-interpretable semantic features propagate through the model and influence its predictions. Finally, we validate the utility of our learned circuits by leveraging their insights to achieve comparable performance at substantially lower cost on a domain-generalization task.
