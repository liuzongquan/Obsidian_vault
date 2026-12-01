---
title: "Predicting Memorization Before Fine-Tuning Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38437"
tags: ["记忆预测", "微调隐私", "ROC-AUC"]
---

# Predicting Memorization Before Fine-Tuning Language Models

提出免微调的序列记忆预测方法，仅用基座特征与单次微调标签训练分类器，多数场景ROC-AUC超0.9。

[阅读原文](https://arxiv.org/abs/2611.38437)

## 内容

arXiv:2611.38437v1 Announce Type: new
Abstract: Language models are known to memorize and later regurgitate their training data, raising serious concerns when it is sensitive. Fine-tuning data is often private and proprietary, so a practitioner benefits from knowing which sequences will be memorized before training begins. Existing methods for predicting fine-tuning memorization still require partially training the target model. We show that memorization in a target model can be predicted without fine-tuning that model at all. We compute features from the pretrained base model and fit a classifier on memorization labels from a single fine-tuning run to predict the sequences future runs will memorize. This classifier reaches an ROC-AUC of at least 0.9 in most cases across six domains (FineWeb, Enron, PG-19, The Stack, OpenWebMath, WildChat) and three model families (Pythia, Qwen-2.5, Llama-3.2). Moreover, a classifier trained on a single domain, model family, & model size predicts memorization in unseen domains, families, and sizes. We further find that the learnability of a sequence shapes how it gets memorized. Finally, we study scaling laws for memorization on a Qwen-2.5 ladder from 0.5B to 14B, and find that both the memorization rate and our classifier's precision follow a power law in model size, with memorization growing as $N^{0.39}$ to $N^{0.83}$.
