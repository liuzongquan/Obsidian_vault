---
title: "No Single Tokenizer Feature Reliably Predicts Downstream Language Model Performance"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21679"
tags: ["分词器评测", "下游性能", "跨语言"]
---

# No Single Tokenizer Feature Reliably Predicts Downstream Language Model Performance

分析约200个模型与分词器，发现没有任何单一分词器内在指标能跨模型族、任务与语言稳定预测下游表现。

[阅读原文](https://arxiv.org/abs/2610.21679)

## 内容

arXiv:2610.21679v1 Announce Type: new
Abstract: Tokenization is a critical component of the language modeling pipeline, but it is poorly understood. Tokenizers can impact downstream performance, but there is currently mixed evidence about which tokenizer features predict a better language model without requiring a full training run. In this paper, we analyze approximately 200 language models trained on nine different languages. We evaluate both models and their tokenizers and test whether there is a relationship between any proposed intrinsic tokenizer evaluations and model performance, as measured by a wide variety of benchmarks. Despite the quantity and variety of proposed intrinsic tokenizer metrics, we find that none consistently predicts downstream performance across model families, tasks, and languages. This motivates the need for novel tokenizer evaluation metrics and approaches. We propose novel linguistically grounded metric introduced in this work shows that new metrics can capture aspects of tokenizer quality that existing metrics miss, though their predictive power is likely to vary across model families, languages, and tasks.
