---
title: "Variable names provide priors: semantic grounding enables data-efficient numerical prediction by large language models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02637"
tags: ["变量名", "数值预测", "贝叶斯更新"]
---

# Variable names provide priors: semantic grounding enables data-efficient numerical prediction by large language models

发现变量名与数值的语义匹配让五个LLM在20个数据集的少样本数值预测中媲美或超过七种监督模型。

[阅读原文](https://arxiv.org/abs/2611.02637)

## 内容

arXiv:2611.02637v1 Announce Type: new
Abstract: Large language models (LLMs) have achieved strong performance across diverse tasks, from question answering to code generation. Recent studies have found that LLMs can perform numerical prediction on tabular datasets via in-context learning. However, it remains unclear under what conditions and how LLMs use variable names and in-context examples for numerical prediction. Here we show that semantic grounding, the match between variable names and the values they describe, allows five LLMs without task-specific training to match or outperform seven supervised machine learning (ML) models across 20 datasets from nine scientific domains, particularly when examples are scarce. Reasoning traces indicate that variable names allow LLMs to draw on domain-specific knowledge acquired during pretraining. Using controlled tasks based on physical formulas, we further show that LLMs integrate domain-specific knowledge with in-context examples in a way consistent with Bayesian updating. Specifically, when the relationship between the inputs and the target cannot be inferred from the examples alone, LLMs rely on domain-specific knowledge as the prior. Conversely, as contradicting examples accumulate, LLM predictions shift progressively towards these examples, which act as the likelihood. Our work reveals how LLMs use domain-specific knowledge in numerical prediction and positions them as data-efficient predictors for data-scarce scientific domains.
