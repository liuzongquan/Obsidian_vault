---
title: "Revisiting Generative vs. Dense Retrieval: A Static Value Prior Reverses the Gap"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19065"
tags: ["生成式检索", "稠密检索", "静态价值先验"]
---

# Revisiting Generative vs. Dense Retrieval: A Static Value Prior Reverses the Gap

发现静态物品价值先验可反转生成式检索相对稠密检索的优势，14B SID-LLM弱于小稠密编码器。

[阅读原文](https://arxiv.org/abs/2610.19065)

## 内容

arXiv:2610.19065v1 Announce Type: cross
Abstract: Generative retrieval (GR) has emerged as a strong candidate generator for sequential recommendation as language models and semantic-item identifiers have improved. However, GR is not a uniformly stronger replacement of dense retrieval (DR) in online retail candidate generation. We examine their differences on two Amazon Toys datasets under different metrics. GR leads on best relevant item value among users both methods cover, while DR leads on exact-target recall and relevant value across the ranked list. With deep analysis, we find that popularity contributes the most to GR's measured value lead. Adding the same static item value to DR in one reranking step reverses this lead and keeps recall above GR. Finally, on an industrial-scale internal e-commerce dataset with LLM-judged relevance, we show that a 14B SID-LLM still underperforms a $47\times$ smaller dense encoder.
