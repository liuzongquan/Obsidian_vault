---
title: "PolyMemDB: A Polyglot Database System for AI Memory Management"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.25577"
tags: ["PolyMemDB", "Agent记忆", "多模存储"]
---

# PolyMemDB: A Polyglot Database System for AI Memory Management

提出面向Agent记忆的多模数据库PolyMemDB，结合图/向量/时空存储与概率推理解决事实冲突。

[阅读原文](https://arxiv.org/abs/2608.25577)

## 内容

arXiv:2608.25577v2 Announce Type: replace-cross
Abstract: With the widespread adoption of personal intelligent agents, users generate massive, heterogeneous data during long-term interactions. Leveraging this data as long-term memory helps reduce token overhead and deliver personalized experiences. However, existing memory systems face two primary limitations: they rely on single-storage paradigms that fragment multi-dimensional data, and they lack fine-grained data provenance to resolve long-term factual conflicts, thereby worsening LLM hallucinations.
In this demonstration, we introduce PolyMemDB, a novel system tailored for managing agent memory. PolyMemDB has a polyglot storage architecture designed to track and manage various memory types, including graph, vector, probability and spatial-temporal data. To ensure factual consistency and reduce hallucinations, it features a probabilistic inference engine that integrates temporal decay with semiring aggregation, resolving long-term factual conflicts, providing detailed data provenance, and enabling users to trace reasoning chains transparently.
