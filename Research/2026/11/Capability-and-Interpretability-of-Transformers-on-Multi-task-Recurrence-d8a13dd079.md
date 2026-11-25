---
title: "Capability and Interpretability of Transformers on Multi-task Recurrence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31260"
tags: ["Transformer", "循环任务", "机制可解释性"]
---

# Capability and Interpretability of Transformers on Multi-task Recurrence

用有限循环群上的线性循环任务族研究Transformer能力，发现切换显式规则比识别潜在规则更简单，并用线性探针揭示多规则表征方式。

[阅读原文](https://arxiv.org/abs/2611.31260)

## 内容

arXiv:2611.31260v1 Announce Type: cross
Abstract: Transformers are widely used in various language tasks, with limited understanding of their internal mechanisms. Motivated by the recurrent structure of many linguistic rules, we study the capability and interpretability of Transformers through a controlled family of linear recurrence tasks over finite cyclic groups. These tasks range from executing a single fixed rule to identifying a latent rule from context and switching between explicitly specified rules, with and without input masking. Through extensive experiments across different configurations, we find that switching specified rules is simpler than identifying latent rules for Transformers in general. We also identify how several key factors affect the generalization capability of Transformers, including the depth, width, and the algebraic structure of the linear recurrence. Curriculum training is extremely useful when the number of rules is large. With standard tools in mechanistic interpretability like linear probing and input patching, our study reveals how Transformers represent, identify, and execute multiple rules.
