---
title: "Multimodal In-Context Learning with Explicit Rule Induction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41754"
tags: ["ERIM", "多模态上下文学习", "规则归纳"]
---

# Multimodal In-Context Learning with Explicit Rule Induction

提出ERIM在演示样本上显式归纳潜在规则，结合冷启动SFT与强化学习提升多模态上下文学习表现。

[阅读原文](https://arxiv.org/abs/2610.41754)

## 内容

arXiv:2610.41754v1 Announce Type: new
Abstract: A central challenge in multimodal in-context learning (MICL) arises from tasks that are ill-defined without context and require uncovering the underlying rules from demonstrations. Existing methods predominantly treat MICL as direct input-output mapping, overlooking the importance of explicitly inducing and reasoning over such rules, limiting both performance and interpretability. We propose ERIM, Explicit Rule-Induction for Multimodal In-Context Learning, a unified framework that enhances MICL by explicitly inducing the latent rules governing demonstration samples. Leveraging the reasoning ability of multi-modal large language model (MLLM), ERIM constructs rule-centric MICL datasets, introduces explicit supervision for rule induction, and fine-tunes MLLM to perform explicit rule-induction via a two-stage training strategy that combines mixed cold-start supervised fine-tuning with reinforcement learning. Extensive experiments show consistent performance improvements across diverse MICL settings and demonstrate that correctly inducing underlying rules directly leads to stronger and more stable performance.
