---
title: "GLM-RAG: Graph Language Models for Graph-Based Retrieval-Augmented Generation"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 83
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.28397"
tags: ["GLM-RAG", "图语言模型", "检索增强"]
---

# GLM-RAG: Graph Language Models for Graph-Based Retrieval-Augmented Generation

提出GLM-RAG，用图语言模型检索器提升多跳RAG与跨域泛化，在两项多跳基准达SOTA。

[阅读原文](https://arxiv.org/abs/2607.28397)

## 内容

arXiv:2607.28397v2 Announce Type: replace
Abstract: Retrieval-augmented generation (RAG) over knowledge graphs requires retrievers that can effectively capture both graph structure and semantic information. Recent approaches have explored graph neural network (GNN)-based retrievers to model graph topology in multi-hop reasoning tasks. In parallel, graph language models (GLMs) have emerged as a promising paradigm that integrates graph reasoning and the semantic capabilities of language models. In this work, we introduce a GLM-based retriever and investigate the comparative strengths of GLM-based, GNN-based, and traditional vector-search-based retrievers in single- and multi-hop RAG settings, and with a particular focus on transferability to unseen domains. Our findings suggest that finetuned GLM retrievers generalize better out of domain, achieving SOTA on two multi-hop benchmarks. On in-domain multi-hop QA datasets they remain comparable to prior work, with promising scaling as parameters and subgraph coverage increase. GNN-based retrievers achieve higher graph coverage with an efficient training setup, whereas the vector-search baseline excels at single-hop datasets.
