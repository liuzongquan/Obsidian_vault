---
title: "Training with Subword Variants Delays Overfitting in Repeated-Data Language Modeling"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.02867"
tags: ["子词变体", "数据增强", "过拟合"]
---

# Training with Subword Variants Delays Overfitting in Repeated-Data Language Modeling

用非规范子词变体做保义数据增强，在重复数据预训练中延迟过拟合。

[阅读原文](https://arxiv.org/abs/2601.02867)

## 内容

arXiv:2601.02867v3 Announce Type: replace
Abstract: Subword tokenization introduces a computational layer in language models, where many distinct token sequences decode to the same surface form while preserving meaning, yet induce different internal computations. Despite this non-uniqueness, language models are typically trained using a single canonical deterministic tokenization. In this work, we use non-canonical subword variants as a strictly meaning-preserving form of data augmentation. We introduce a lightweight training architecture that conditions canonical next-token prediction on sampled subword variants via an auxiliary causal encoder and block-causal cross-attention, without modifying the training objective or token interface. In data-constrained pretraining, augmentations with subword variants consistently delay overfitting under repeated data exposure and reduce held-out next-token loss across evaluation datasets. In multilingual fine-tuning, we find that the effectiveness of training with auxiliary subwords depends on tokenizer quality: gains are strongest when canonical tokens are highly compressed and diminish when the tokenizer already over-fragments the input.
