---
title: "Multi-layer Cross-attention is Provably Optimal for Multi-modal In-context Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.04872"
tags: ["交叉注意力", "多模态ICL", "贝叶斯最优"]
---

# Multi-layer Cross-attention is Provably Optimal for Multi-modal In-context Learning

理论证明单层自注意力无法在多模态上下文学习中达到贝叶斯最优，多层线性化交叉注意力可证明最优。

[阅读原文](https://arxiv.org/abs/2602.04872)

## 内容

arXiv:2602.04872v5 Announce Type: replace-cross
Abstract: Recent progress has rapidly advanced our understanding of the mechanisms underlying in-context learning in modern attention-based neural networks. However, existing results focus exclusively on unimodal data; in contrast, the theoretical underpinnings of in-context learning for multi-modal data remain poorly understood. We introduce a mathematically tractable framework for studying multi-modal learning and explore when transformer-like architectures can recover Bayes-optimal performance in-context. To model multi-modal problems, we assume the observed data arises from a latent factor model. Our first result comprises a negative take on expressibility: we prove that single-layer self-attention models fail to recover the Bayes-optimal predictor uniformly over the task distribution. To address this limitation, we introduce a novel, linearized cross-attention mechanism, which we study in the regime where both the number of cross-attention layers and the context length are large. We show that this cross-attention mechanism is provably Bayes optimal when optimized using gradient flow. Our results underscore the benefits of depth for in-context learning and establish the provable utility of cross-attention for multi-modal distributions.
