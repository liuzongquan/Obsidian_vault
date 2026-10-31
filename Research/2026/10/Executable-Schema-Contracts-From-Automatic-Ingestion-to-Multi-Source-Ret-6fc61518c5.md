---
title: "Executable Schema Contracts: From Automatic Ingestion to Multi-Source Retrieval"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.05415"
tags: ["Schema契约", "多源检索", "知识图谱"]
---

# Executable Schema Contracts: From Automatic Ingestion to Multi-Source Retrieval

从多源原始数据自动发现可执行schema，作为知识图谱构建与查询期多工具检索路由的共享契约。

[阅读原文](https://arxiv.org/abs/2606.05415)

## 内容

arXiv:2606.05415v2 Announce Type: replace-cross
Abstract: Real-world data spans tables, documents, and semi-structured files with implicit semantics. Querying this data requires integrating evidence across inconsistent schemas and formats, yet existing approaches either demand costly manual engineering or bypass structure entirely. We present a system that automatically discovers an executable schema from raw multi-source data and uses it as a shared contract for knowledge graph construction and query-time retrieval. A closed-world field catalog constrains LLM-based schema discovery to attested fields; deterministic structural analysis infers identity keys, foreign keys, and source hierarchy; and the resulting schema drives extraction, deduplication, and cross-source linking into a provenance-aware knowledge graph. At query time the schema -- optionally extended via a monotonic protocol -- conditions a multi-tool agent routing retrieval across structured lookup, graph traversal, and vector search, returning grounded answers with traceable citations. In controlled zero-shot comparisons using the same LLM, data, and evaluation harness, the system improves over retrieval-only and decomposition-based baselines across four QA benchmarks, with ablations showing that schema-conditioned routing, structural intelligence, and schema-guided construction each contribute to the gains.
