---
title: "QESChunker: A Single Objective Unifies Overlapping and Non-Overlapping Chunking for RAG"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36557"
tags: ["QESChunker", "RAG分块", "问题证据监督"]
---

# QESChunker: A Single Objective Unifies Overlapping and Non-Overlapping Chunking for RAG

提出QESChunker用问题-证据监督统一构建重叠与非重叠分块索引，完整证据召回在多数设置优于现有分块方法。

[阅读原文](https://arxiv.org/abs/2610.36557)

## 内容

arXiv:2610.36557v1 Announce Type: cross
Abstract: Chunking is a fundamental preprocessing step in retrieval-augmented generation (RAG), yet most existing chunkers rely primarily on heuristics. We introduce the Question--Evidence-Supervised Chunker (QESChunker), to our knowledge the first method for constructing static chunk indices from question--evidence supervision. QESChunker constructs document-specific chunk indices by optimizing over human-annotated or LLM-generated question--evidence pairs, without access to held-out test queries. We formulate non-overlapping and overlapping index construction through a unified question--evidence utility-maximization objective, turning chunking into a supervised combinatorial optimization problem. Under the non-overlap constraint, the objective decomposes over chunks and can be optimized exactly in polynomial time by dynamic programming. When overlap is allowed, the objective becomes monotone submodular; exact optimization is NP-hard, but our greedy achieves a $(1-1/\sqrt{e})$-approximation. Across two self-constructed and three public datasets, both variants outperform existing chunking methods in complete-evidence recall in nearly all evaluated settings, under the same overlap regime and a fixed hybrid retriever. These results recast chunking as supervised, budget-aware index construction for evidence retrieval.
