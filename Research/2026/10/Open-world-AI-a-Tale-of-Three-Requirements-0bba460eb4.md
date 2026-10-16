---
title: "Open-world AI: a Tale of Three Requirements"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20782"
tags: ["开放世界", "推理时学习", "表征"]
---

# Open-world AI: a Tale of Three Requirements

论证开放世界AI需推理时学习、丰富表征与预测性解耦三项要求，8B以内模型未满足者随相关数据累积反而退化。

[阅读原文](https://arxiv.org/abs/2610.20782)

## 内容

arXiv:2610.20782v1 Announce Type: new
Abstract: The closed world asks AI for specialized competence and lets it manufacture the iid data its theory assumes: a fixed criterion licenses collecting examples until the task is covered. The open world asks for versatility --- taking up tasks a machine was not built for, from few examples and with little prior from a human designer --- and offers data that is grouped, not shuffled. Its tasks are not known in advance, so a machine must do inference-time learning (1st requirement). Modeling tasks as sharing latent factors and decomposing the training objective, we derive two more: a \*rich representation\*, retaining more than iid generalization requires, and a predictive disentanglement that aligns inputs and outputs into matched low-dimensional groups. The analysis further predicts the need for a consistent inner learner, and the benefit of long contexts spanning related tasks. We test these claims on language models up to 8B, asking whether a model has a property (qualitative) rather than how much it wins (quantitative). Models that meet the requirements improve as data from related tasks accumulates; the rest degrade, and neither scale nor layer-type interleaving repairs this.
