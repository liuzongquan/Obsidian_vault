---
title: "Ambient LLMs: Data-Efficient Supervised Fine-tuning via Temperature Matching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23229"
tags: ["Ambient SFT", "温度匹配", "数据高效"]
---

# Ambient LLMs: Data-Efficient Supervised Fine-tuning via Temperature Matching

提出Ambient SFT，用预训练模型高温分布作正则，提升数据高效微调并缓解遗忘。

[阅读原文](https://arxiv.org/abs/2611.23229)

## 内容

arXiv:2611.23229v1 Announce Type: cross
Abstract: Collecting large-scale, diverse, and high-quality post-training datasets for autoregressive language models is challenging. Consequently, Supervised Fine-Tuning (SFT) is typically applied to datasets significantly smaller than those used for pre-training, which leads to overfitting and the catastrophic forgetting of the tails of the data distribution. To prevent this collapse, we introduce Ambient SFT, a principled framework for leveraging imperfect predictions to augment the fine-tuning set. In our method, a "frozen" version of the pre-trained model serves as a noisy teacher that the fine-tuned model must match at a coarse level. In particular, we require that the high-temperature versions of the conditional distributions produced by the post-training model should match the high-temperature versions of the pre-training ones. The temperature hyperparameter controls the level of trust in the pre-trained model, with the limit $T\to \infty$ reverting back to regular SFT and $T=1$ to knowledge distillation. We demonstrate that our approach outperforms standard SFT across domain adaptation, instruction-tuning, and reasoning, leading for up to $21\%$ average relative improvement to standard SFT.
