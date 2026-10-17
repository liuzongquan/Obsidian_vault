---
title: "RT-J: Large-Scale Pretraining of Relational Transformers for Context-Efficient Predictions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17867"
tags: ["RT-J", "关系Transformer", "上下文高效"]
---

# RT-J: Large-Scale Pretraining of Relational Transformers for Context-Efficient Predictions

提出86M参数关系基础模型RT-J，在RelBench上下文回归中平均少用10倍样例。

[阅读原文](https://arxiv.org/abs/2610.17867)

## 内容

arXiv:2610.17867v3 Announce Type: replace-cross
Abstract: Foundation models for tables and relational databases are increasingly used for predictive tasks across various scientific and industrial domains. However, adapting existing models to unseen datasets requires tens of thousands of examples. Here we introduce RT-J, an 86M-parameter relational foundation model (RFM) that makes accurate predictions even with hundreds of in-context examples or fewer. To achieve this, we first assemble the Join, a large collection of 639 web-crawled databases with 6,023 LLM-generated forecasting tasks. We pretrain with long contexts of up to 8,192 database cells, using in-context examples from a novel lightweight random-walk retriever. Finally, we leverage context tuning and ensembling to scale up test-time compute. On in-context regression tasks from RelBench, RT-J requires 10x fewer examples on average to match strong feature engineering pipelines with LLM-agent or RDBLearn featurizers and TabICLv2 or LightGBM predictors. Overall, our work pushes the frontier for context-efficient predictions on relational data and highlights the importance of real-world semantics, context engineering and large-scale pretraining for RFMs.
