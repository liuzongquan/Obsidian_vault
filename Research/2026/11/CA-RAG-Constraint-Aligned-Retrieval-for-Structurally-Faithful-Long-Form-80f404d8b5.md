---
title: "CA-RAG: Constraint-Aligned Retrieval for Structurally Faithful Long-Form Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33497"
tags: ["CA-RAG", "检索增强", "约束对齐"]
---

# CA-RAG: Constraint-Aligned Retrieval for Structurally Faithful Long-Form Generation

提出CA-RAG用本体约束与政策知识图谱增强检索，k=6时Precision从0.5268升至0.5692，提升合规敏感长文生成可靠性。

[阅读原文](https://arxiv.org/abs/2611.33497)

## 内容

arXiv:2611.33497v1 Announce Type: new
Abstract: Retrieval-augmented generation (RAG) typically optimises evidence selection for semantic relevance, whereas compliance-sensitive long-form generation also requires evidence supporting explicit structural obligations. Semantically relevant retrieval may therefore omit information needed for mandatory downstream clauses. We propose Constraint-Aligned RAG (CA-RAG), a retrieval-conditioning framework that augments section-specific queries with ontology-derived structural constraints and policy-grounded knowledge-graph relations before evidence selection. Retrieval-only evaluation with manually annotated evidence shows consistent improvements across retrieval budgets. At $k=6$, CA-RAG increases Precision@$k$ from $0.5268$ to $0.5692$, pooled Recall@$k$ from $0.5402$ to $0.5950$, and F1@$k$ from $0.5389$ to $0.5672$ over standard RAG. Generation experiments further show improvements in compliance and reliability in several model--domain settings, while generation-only constraints achieve higher clause coverage but lower overall compliance and reliability. These results indicate that structurally aligned retrieval can improve evidence sufficiency in compliance-sensitive long-form generation.
