---
title: "GLANCE: Global-Local Alignment of Neural and Contextual Embeddings for Brain-Language Sentence Retrieval"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06225"
tags: ["GLANCE", "sEEG", "句子检索"]
---

# GLANCE: Global-Local Alignment of Neural and Contextual Embeddings for Brain-Language Sentence Retrieval

提出全局-局部对齐框架GLANCE，从自然观影时的sEEG信号检索句子，13段记录Recall@10均超随机参考。

[阅读原文](https://arxiv.org/abs/2612.06225)

## 内容

arXiv:2612.06225v1 Announce Type: new
Abstract: Identifying heard language from neural activity requires models that align distributed, time-varying brain signals with linguistic representations. We introduce GLANCE (Global-Local Alignment of Neural and Contextual Embeddings), a framework for sentence retrieval from stereo-electroencephalography (sEEG) recorded during naturalistic movie viewing. GLANCE combines recurrent temporal encoding and spatial attention with complementary global and local matching pathways. The global pathway aligns a neural sentence representation with candidate sentence embeddings, while the local pathway compares time-resolved neural features with contextual candidate-word embeddings, without requiring word-onset supervision or a fixed word-to-time alignment. Training combines a multi-positive contrastive objective that accounts for repeated transcripts, lightweight adaptation of frozen text features, and paired full and partially masked neural views. We evaluate GLANCE on 13 recordings from four Brain Treebank participants using temporally blocked splits. Under 100-way within-movie retrieval, GLANCE achieves subject-averaged Recall@10 of 15.13% with standard candidates and 14.20% with duration-matched candidates. Mean Recall@10 exceeds the 10% random-ranking reference in all 13 recordings under both protocols. These findings support global-local embedding alignment for retrieving heard sentences from intracranial activity during naturalistic movie viewing.
