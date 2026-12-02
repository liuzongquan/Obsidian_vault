---
title: "Bayesian Graphical Memory for Active Evidence Retrieval in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01614"
tags: ["贝叶斯图记忆", "RAG", "主动证据检索"]
---

# Bayesian Graphical Memory for Active Evidence Retrieval in Large Language Models

提出可更新贝叶斯图记忆的RAG框架，用后验熵与期望信息增益选择证据；在六个LLM上优于向量和图检索基线。

[阅读原文](https://arxiv.org/abs/2612.01614)

## 内容

arXiv:2612.01614v1 Announce Type: new
Abstract: Equipping large language models (LLMs) with external knowledge through retrieval-augmented generation (RAG) has become standard for knowledge-intensive reasoning. Yet prevailing vector- and graph-based retrieval pipelines organize external corpora via semantic similarity or deterministic entity-relation links. Lacking an explicit joint probability distribution over task variables, such systems struggle to exploit statistical dependencies across historical records or to judge which missing observations matter most under partial observability. In this paper, we introduce a retrieval-augmented reasoning framework grounded in updatable Bayesian graphical memory. Our approach abstracts recurring task variables and discrete states from historical records into a Bayesian network that explicitly captures conditional dependencies. Given a query with incomplete evidence, the framework performs Bayesian inference to estimate target posteriors, measures predictive uncertainty via posterior entropy, and prioritizes unobserved candidate evidence by expected information gain. Observed evidence, inferred posteriors, and uncertainty summaries are then fused with the textual input to guide LLM prediction. Evaluations across six LLMs demonstrate consistent improvements over vector- and graph-based baselines in predictive accuracy, retrieval efficiency, and continual memory updating.
