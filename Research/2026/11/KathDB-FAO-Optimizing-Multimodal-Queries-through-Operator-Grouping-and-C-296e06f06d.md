---
title: "KathDB-FAO: Optimizing Multimodal Queries through Operator Grouping and Code Reuse"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.28761"
tags: ["KathDB-FAO", "多模态查询", "成本降76%"]
---

# KathDB-FAO: Optimizing Multimodal Queries through Operator Grouping and Code Reuse

KathDB-FAO把多模态查询拆成细粒度函数算子并按查询合并复用，端到端单查询成本平均降76%。

[阅读原文](https://arxiv.org/abs/2609.28761)

## 内容

arXiv:2609.28761v2 Announce Type: replace-cross
Abstract: Advances in multimodal large language models (multimodal LLMs) allow data systems to answer analytical queries over text and images alongside relational tables, but at a significant cost for large-scale data. Existing systems reduce this cost through rewrite rules written in advance, which cannot use the logic of an individual query or the semantics of the data it processes. To address this challenge, we design, implement, and evaluate KathDB-FAO, a query evaluation system over multimodal data. KathDB-FAO decomposes a complex query into an execution plan of fine-grained steps, which we call Function-as-Operators (FAOs). To reduce execution cost, it searches for subsets of these FAOs to implement together as one function, enabling query-specific optimizations that make fewer model calls. Synthesizing these functions with a frontier model has its own cost, yet we observe that synthesized FAOs often recur across queries. To further reduce plan generation cost, KathDB-FAO uses pre-built functions and reuses functions synthesized for earlier queries. On SemBench and an additional workload, KathDB-FAO achieves quality comparable to the strongest competing system while reducing end-to-end cost per query by 76% on average.
