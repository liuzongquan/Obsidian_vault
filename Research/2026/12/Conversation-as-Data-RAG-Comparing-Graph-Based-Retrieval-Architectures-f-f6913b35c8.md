---
title: "Conversation-as-Data RAG: Comparing Graph-Based Retrieval Architectures for Cross-Meeting Question Answering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41208"
tags: ["CAD-RAG", "跨会议问答", "GraphRAG"]
---

# Conversation-as-Data RAG: Comparing Graph-Based Retrieval Architectures for Cross-Meeting Question Answering

比较图式RAG在跨会议问答中的表现，GraphRAG因索引时综合取得最高总分。

[阅读原文](https://arxiv.org/abs/2611.41208)

## 内容

arXiv:2611.41208v1 Announce Type: new
Abstract: Modern project-based organizations record what happened but rarely capture "why": the rationale behind decisions is often lost when the people involved leave. This "Contextual Blind Spot" motivates the need for retrieval systems that preserve decision-making rationale across multiple related conversations, a scenario existing RAG evaluations rarely test. This report presents CAD-RAG, a Contextual Knowledge Graph-based RAG pipeline for cross-meeting question answering, evaluated against two baselines, HippoRAG and GraphRAG, on a 32-question cross-meeting benchmark over the AMI Meeting Corpus, using both LLM-as-judge and human scoring. GraphRAG achieves the highest overall score, an advantage best explained not by model capability, but by when synthesis occurs: GraphRAG synthesizes at indexing time, while CAD-RAG and HippoRAG defer synthesis to generation, at a lower verbosity cost. All three systems handle negation-based questions well, and the LLM judge and human scoring agree on the top-ranked system (GraphRAG) but differ in score magnitude and in the ordering of the two lower-ranked systems.
