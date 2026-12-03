---
title: "Nemotron 3.5 Embed and Rerank: Open State-of-the-Art Models for Multimodal and Multilingual Retrieval"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02850"
tags: ["Nemotron", "多模态检索", "开放权重"]
---

# Nemotron 3.5 Embed and Rerank: Open State-of-the-Art Models for Multimodal and Multilingual Retrieval

英伟达发布Nemotron 3与3.5 Embed/Rerank开放权重检索模型，多语言与视觉文档检索达SOTA。

[阅读原文](https://arxiv.org/abs/2612.02850)

## 内容

arXiv:2612.02850v1 Announce Type: new
Abstract: We present Nemotron 3 Embed and Nemotron 3.5 Embed and Rerank, a family of open-weight retrieval models spanning multilingual text retrieval, visual document retrieval, and reranking. The family provides embedding and reranking models at 8B and 1B scales. Nemotron 3 Embed establishes multilingual text representations through backbone adaptation and retrieval training. Nemotron 3.5 Embed extends these models to document images while preserving their text embeddings, allowing existing text indexes to be reused. Retrieval-aware pruning and knowledge distillation produce compact models that retain strong retrieval quality while reducing model size and inference cost. Nemotron 3.5 Rerank complements the embedding models with pointwise relevance scoring over text, image, and the combined modalities. We document the architectures, training data, and training procedures, and evaluate retrieval quality and serving efficiency across the family. The family achieves state-of-the-art results on RTEB, on ViDoRe v3 among single-vector retrieval models, and on the ViDoRe v3.1 reranking evaluation (leaderboard standing as of 11-30-2026). Experiments further show that adding reranking improves retrieval accuracy while reducing agent inference token usage. We release the model weights under licenses permitting commercial use, together with recipes for domain adaptation.
