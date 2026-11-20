---
title: "Similarity-based OSF Logic for Flexible SPARQL Query Answering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26261"
tags: ["OSF逻辑", "SPARQL", "模糊推理"]
---

# Similarity-based OSF Logic for Flexible SPARQL Query Answering

更新fosf推理器，用相似度OSF逻辑支持RDF知识图谱上的灵活SPARQL查询重写。

[阅读原文](https://arxiv.org/abs/2611.26261)

## 内容

arXiv:2611.26261v1 Announce Type: new
Abstract: We present an updated version of fosf, a reasoner for fuzzy order-sorted feature (OSF) logic, with support for flexible SPARQL query answering over RDF knowledge graphs. Fuzzy OSF logic is a knowledge representation and reasoning language where feature symbols denote functions and sort symbols denote fuzzy sets. Sorts are organized in a fuzzy subsumption relation that extends to OSF terms, record-like structures representing classes of entities. The unification algorithm for these structures provides a calculus of fuzzy type subsumption. The latest release of fosf introduces support for similarity-based reasoning by extending the OSF language with a similarity relation among sorts, alongside a translation engine for compiling OSF terms into standard SPARQL. Queries expressed as OSF terms undergo fuzzy ontology-aware rewriting prior to translation. This process incorporates an OSF theory of sort definitions, feature domain and range declarations, and fuzzy subsumption and similarity relations through fuzzy OSF constraint normalization. This rewriting enables flexible query answering by returning approximate solutions, allowing queries that would otherwise be inconsistent with the underlying ontology to yield relevant results.
