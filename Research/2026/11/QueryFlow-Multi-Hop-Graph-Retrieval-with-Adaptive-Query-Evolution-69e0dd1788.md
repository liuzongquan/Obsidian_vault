---
title: "QueryFlow: Multi-Hop Graph Retrieval with Adaptive Query Evolution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04625"
tags: ["QueryFlow", "多跳检索", "图检索"]
---

# QueryFlow: Multi-Hop Graph Retrieval with Adaptive Query Evolution

让查询状态与图证据表示协同演化，多跳问答R@10与LLM准确率分别提升约5和8个百分点。

[阅读原文](https://arxiv.org/abs/2611.04625)

## 内容

arXiv:2611.04625v1 Announce Type: cross
Abstract: Multi-hop retrieval-augmented generation (RAG) supports Web information seeking and fact verification by recovering complementary evidence across related pages within a limited retrieval budget. Scoring evidence independently against the original question can miss supporting units whose relevance emerges through intermediate facts. Iterative retrieval incorporates these facts into subsequent queries, while graph retrieval explicitly models relations among evidence units. Yet fixed-query graph retrievers update entity representations without adapting the query condition to accumulated relational context. We view multi-hop evidence recovery as the coupled evolution of evidence representations and query conditions, with accumulated context informing both what the retriever represents and how it searches for complementary evidence. QueryFlow realizes this perspective by recurrently integrating query-conditioned summaries of graph context into a shared query state, which controls boundary inputs and relation features for subsequent propagation. Across four representative multi-hop question answering (QA) datasets, QueryFlow achieves macro Recall@10 (R@10), Full Recall@10 (FR@10), and LLM-Acc gains of 4.98, 8.40, and 8.0 percentage points over representative baselines, respectively.
