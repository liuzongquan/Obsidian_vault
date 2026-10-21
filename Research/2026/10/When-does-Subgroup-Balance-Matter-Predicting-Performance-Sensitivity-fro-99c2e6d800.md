---
title: "When does Subgroup Balance Matter? Predicting Performance Sensitivity from Latent Separability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2512.09496"
tags: ["子群平衡", "潜在可分性", "数据平衡"]
---

# When does Subgroup Balance Matter? Predicting Performance Sensitivity from Latent Separability

提出潜在分离假说，解释子群代表性对微调性能影响取决于预训练表征中的子群分离度。

[阅读原文](https://arxiv.org/abs/2512.09496)

## 内容

arXiv:2512.09496v2 Announce Type: replace-cross
Abstract: Unequal representation of demographic groups in training data poses challenges to model generalisation across populations. Standard practice assumes that balancing subgroup representation always optimises performance. However, recent empirical results contradict this assumption: in some cases, imbalanced data distributions actually improve subgroup performance, and in others, subgroup performance is unaffected by the absence of an entire subgroup during training. We propose the latent separation hypothesis, which states that a fine-tuned model's dependence on subgroup representation is determined by the degree of separation between subgroups in the latent space of the pre-trained model. We formalise this hypothesis, provide theoretical analysis, validate it empirically across four vision and language datasets, and present preliminary evidence of a causal role through regularisation experiments. Finally, we show how quantitative analysis of latent subgroup separation can inform practical data collection and balancing decisions when fine-tuning foundation models.
