---
title: "KnowMe Paper Radar: Lightweight Discovery of Promising Papers in the Age of Autoresearch"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23702"
tags: ["KnowMe", "论文发现", "NDCG@10"]
---

# KnowMe Paper Radar: Lightweight Discovery of Promising Papers in the Age of Autoresearch

论文提出KnowMe Paper Radar，融合多源证据做个性化论文发现，缓存摘要使NDCG@10从0.412升至0.598。

[阅读原文](https://arxiv.org/abs/2611.23702)

## 内容

arXiv:2611.23702v1 Announce Type: new
Abstract: The growing volume of topically similar papers makes it difficult to identify new work that can offer useful research insights or methodological guidance. We present KnowMe Paper Radar, a lightweight discovery tool that combines multiple sources of evidence into personalized reading priorities. Users specify topics, priorities, exclusions and dates; the system brings together topical relevance, recency, author research histories, collaboration paths and direction-specific institutional context. By exposing each score component and its supporting sources, KnowMe helps readers select promising papers for their current questions and discover relevant work beyond familiar authors. Automatic acquisition, version merging and graph-cache reuse keep this workflow convenient without large language model (LLM) inference during ordinary use. Experiments on 174,640 acquired records show more than threefold faster repeated context preparation, while cached abstracts improve normalized discounted cumulative gain at rank 10 (NDCG@10) from 0.412 to 0.598 on expert-judged retrieval tasks. Complementary analyses examine how the same accumulated records support semantic retrieval, research-history modeling and literature-grounded planning. A browser interface and a structured command-line interface (CLI) make these capabilities available to both researchers and research agents, positioning KnowMe as a practical upstream tool for literature-informed recursive self-improvement (RSI) workflows.
