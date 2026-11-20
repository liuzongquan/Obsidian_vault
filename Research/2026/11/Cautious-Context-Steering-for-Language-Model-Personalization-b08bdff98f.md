---
title: "Cautious Context Steering for Language Model Personalization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.05813"
tags: ["CCS", "上下文引导", "个性化适配"]
---

# Cautious Context Steering for Language Model Personalization

轻量适配器学习何时以及多强地用用户上下文引导冻结模型，参数占比不到0.4%。

[阅读原文](https://arxiv.org/abs/2608.05813)

## 内容

arXiv:2608.05813v2 Announce Type: replace
Abstract: User context can personalize a language model without per-user fine-tuning, but its influence is not equally helpful at every token. Context Steering (CoS) uses a fixed steering strength throughout generation and requires two LM forward passes per step. We propose Cautious Context Steering (CCS), a lightweight adapter that learns when and how strongly to steer a frozen LM using user context. We train the adapter through cautious distillation, using oracle targets built from predictions with and without context. It learns to match the steered distribution where context helps predict the user's preferred token and the context-free base distribution elsewhere. The CCS adapter outperforms both training-free context-based methods and trained personalization baselines in preference alignment across benchmarks. We also introduce GSM8K-P to evaluate task accuracy and task-specific format preferences together. CCS achieves high format adherence while maintaining task accuracy, offering a better balance than the baselines. The CCS adapter adds less than 0.4% of the backbone's parameters. At inference, each decoding step uses one context-conditioned LM forward pass and a lightweight adapter evaluation, reducing generation time on PRISM by approximately 35-36% compared with CoS.
