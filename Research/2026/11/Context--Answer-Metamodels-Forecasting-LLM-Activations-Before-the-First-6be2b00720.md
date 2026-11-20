---
title: "Context--Answer Metamodels: Forecasting LLM Activations Before the First Answer Token"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06837"
tags: ["激活预测", "元模型", "Qwen2.5"]
---

# Context--Answer Metamodels: Forecasting LLM Activations Before the First Answer Token

训练上下文-答案元模型，在首个答案token前预测答案激活分布，并可跨模型零样本迁移。

[阅读原文](https://arxiv.org/abs/2611.06837)

## 内容

arXiv:2611.06837v2 Announce Type: replace-cross
Abstract: Under stochastic decoding, a single context can elicit many different answers from a language model. Characterizing this variation typically requires many expensive autoregressive rollouts, each revealing only one realization. We ask whether the activations produced while reading the context can directly forecast the model's rollout activations. We train context--answer metamodels that map a context activation sequence to point or distribution forecasts of mean-pooled answer activations. We find that (i) the four metamodel families we study forecast mean-pooled answer activations with high fidelity, and the distribution metamodels also capture rollout variability; (ii) performance improves as the training set grows to 500,000 prompts, and the metamodels generalize zero-shot to out-of-domain datasets; (iii) their forecasts retain behavior-predictive signal; and (iv) context activations from Qwen2.5 predict mean-pooled answer activations from Qwen3.5 and Gemma 4, suggesting that activation forecasts can transfer across models. Together, these results suggest that context activation traces can support scalable forecasts of behaviors in LLM answers before the first answer token is generated.
