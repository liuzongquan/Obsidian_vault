---
title: "Context Scaling is No Free Lunch"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.12218"
tags: ["上下文扩展", "信息丰度悖论", "参数记忆"]
---

# Context Scaling is No Free Lunch

提出信息丰度悖论，发现扩大训练上下文窗口只在某中间最优点提升性能，之后反而下降并削弱无上下文时的鲁棒性。

[阅读原文](https://arxiv.org/abs/2608.12218)

## 内容

arXiv:2608.12218v3 Announce Type: replace-cross
Abstract: Large language models are increasingly trained and deployed with long contexts that span documents, code repositories, and interaction histories. This scaling implicitly treats context as a free lunch, assuming that training on longer contexts can only help the model by exposing it to richer evidence. We challenge this view by studying how the context window shapes a model's mode of learning, shifting it between parametric internalization and contextualization. We propose the Information Abundance Paradox, which hypothesizes that abundant relevant information in the training context can reduce the incentive to encode that information parametrically, thereby increasing reliance on context. In pretraining with long documents, increasing the context window improves language modeling, natural language understanding, and closed-book MCQA only up to an intermediate optimum, after which performance consistently declines. In supervised fine-tuning, more task-relevant train-time context improves performance with supporting context, but reduces robustness when context is absent or misleading at test time. Our analysis suggests that this behavior arises when longer context provides a lower complexity solution. Mechanistically, training with informative context shifts gradient pressure from feed-forward networks, often linked to parametric knowledge, toward attention modules, and causal interventions show that this shift increases reliance on context during inference. Our findings therefore suggest that context scaling is no free lunch, even when high-quality long-context data is abundant.
