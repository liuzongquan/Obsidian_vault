---
title: "KGCache: Amortized Subgraph Retrieval for KG Reasoning with LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.07954"
tags: ["KGCache", "知识图谱检索", "缓存加速"]
---

# KGCache: Amortized Subgraph Retrieval for KG Reasoning with LLMs

提出面向KGQA的一跳邻域内存缓存KGCache，兼容ToG与RoG范式，实体缓存最高加速检索1.91倍。

[阅读原文](https://arxiv.org/abs/2608.07954)

## 内容

arXiv:2608.07954v2 Announce Type: replace
Abstract: Large language models can answer knowledge-intensive questions more reliably when they are grounded with knowledge graphs, but systems such as Think-on-Graph and Reasoning-on-Graph repeatedly query the same graph neighborhoods across different questions. In this work, we study this repeated retrieval in Knowledge Graph Question Answering~(KGQA) workloads and propose KGCache, an in-memory cache for one-hop knowledge graph neighborhoods. KGCache is designed to be compatible with both iterative traversal (ToG) and one shot planning (RoG) KGQA paradigms. KGCache is placed between the KGQA engine and the backend serving the KG, so repeated entity requests can be served from cache instead of issuing new KG queries. We evaluate KGCache on WebQSP and CWQ using LRU, LFU, and a trace-aware Oracle policy. Our analysis shows that both datasets contain substantial entity reuse among starting entities and entities reached during traversal. We also explore semantic caching for similar queries, which shows additional hit-rate gains on WebQSP and needs further accuracy testing on CWQ. Entity caching accelerates KG retrieval by up to $1.91\times$, while semantic-context caching achieves up to $1.08\times$ full-system speedup in the evaluated configurations, with each hit being up to $17.98\times$ faster. End-to-end gains are bounded by the share of runtime spent on KG retrieval, so caching is most beneficial when KG access is slow, e.g., with remote or large-scale KG backends.
