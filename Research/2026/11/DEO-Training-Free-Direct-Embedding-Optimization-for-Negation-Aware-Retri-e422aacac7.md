---
title: "DEO: Training-Free Direct Embedding Optimization for Negation-Aware Retrieval"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.09185"
tags: ["DEO", "否定查询检索", "免训练"]
---

# DEO: Training-Free Direct Embedding Optimization for Negation-Aware Retrieval

无需训练地将查询分解为正负成分并做对比式嵌入优化，在否定与排除检索上提升nDCG与多模态召回。

[阅读原文](https://arxiv.org/abs/2603.09185)

## 内容

arXiv:2603.09185v2 Announce Type: replace
Abstract: Recent advances in Large Language Models (LLMs) and Retrieval-Augmented Generation (RAG) have enabled diverse retrieval methods. However, existing retrieval methods often fail to accurately retrieve results for negation and exclusion queries. To address this limitation, prior approaches rely on embedding adaptation or fine-tuning, which introduce additional computational cost and deployment complexity. We propose Direct Embedding Optimization (DEO), a training-free method for negation-aware text and multimodal retrieval. DEO decomposes queries into positive and negative components and optimizes the query embedding with a contrastive objective. Without additional training data or model updates, DEO outperforms baselines on NegConstraint, with gains of +0.0738 nDCG@10 and +0.1028 MAP@100, while improving Recall@5 by +6\% over OpenAI CLIP in multimodal retrieval. These results demonstrate the practicality of DEO for negation- and exclusion-aware retrieval in real-world settings.
