---
title: "How to Guide Relation-Free Graphs? Coverage-Aware Graph Retrieval-Augmented Generation via Syntax-Constrained Propagation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01979"
tags: ["SynCoRAG", "图RAG", "句法约束"]
---

# How to Guide Relation-Free Graphs? Coverage-Aware Graph Retrieval-Augmented Generation via Syntax-Constrained Propagation

提出SynCoRAG无关系图检索方法，结合句法层级图与覆盖感知证据检索；在四个多跳QA数据集上提升有限预算下性能。

[阅读原文](https://arxiv.org/abs/2612.01979)

## 内容

arXiv:2612.01979v1 Announce Type: new
Abstract: Relation-free graph-based retrieval-augmented generation avoids complex relationship extraction and is crucial for improving large language model performance. However, while existing methods reduce offline indexing costs, they are prone to relation mismatch during graph propagation and overlook the diverse coverage of evidence across query relationships. To address these issues, we propose SynCoRAG, a lightweight graph retrieval method that integrates Syntactic constraints and evidence Coverage awareness. Specifically, we first construct a relation-free syntactic hierarchical graph that incorporates syntactic knowledge in the offline indexing stage and use syntactic relation matching as a complementary constraint beyond semantic similarity in the online propagation stage, which achieves relation-aware entity activation while maintaining linear scalability. Furthermore, we design a coverage-aware evidence retrieval mechanism that uses Personalized PageRank to recall globally relevant passages and then evaluates the marginal coverage gain of candidate passages for different query relations in the local context, thereby balancing retrieval relevance and relation completeness. We conduct large-scale experiments on 4 multi-hop question answering benchmark datasets. Experimental results show that SynCoRAG improves performance under a limited budget and provides a competitive solution for multi-hop retrieval on relation-free graphs.
