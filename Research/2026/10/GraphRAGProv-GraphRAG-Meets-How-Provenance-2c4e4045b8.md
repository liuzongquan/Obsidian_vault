---
title: "GraphRAGProv: GraphRAG Meets How-Provenance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37237"
tags: ["GraphRAGProv", "溯源多项式", "SPARQL"]
---

# GraphRAGProv: GraphRAG Meets How-Provenance

GraphRAGProv在RDF图上用SPARQL计算答案及其how-provenance，便于核查GraphRAG依据。

[阅读原文](https://arxiv.org/abs/2610.37237)

## 内容

arXiv:2610.37237v1 Announce Type: new
Abstract: GraphRAG systems often use knowledge graphs to retrieve relevant context for an LLM that produces the final answer. That makes answers more inscrutable and therefore less appealing for domains where transparency is paramount. We present GraphRAGProv, an architecture that executes SPARQL queries over source-grounded RDF graphs to compute answers and their how-provenance polynomials. These polynomials record which statement occurrences were used and how they were combined. Because each occurrence is linked to its source text, users can follow these links to check whether the extracted statements reflect the text and whether the query combines them to answer the question. Querying thereby becomes a way to inspect and evaluate the text-to-graph transformation. Our interactive demo examines 400 cases from two multi-hop QA benchmarks, revealing extraction and query errors even when the final answer is correct.
