---
title: "E^2GraphRAG: Advancing the Empirical Pareto Frontier in Efficiency and Effectiveness for Graph-based RAG"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.24226"
tags: ["E²GraphRAG", "图RAG", "索引效率"]
---

# E^2GraphRAG: Advancing the Empirical Pareto Frontier in Efficiency and Effectiveness for Graph-based RAG

提出E²GraphRAG，用层级摘要树与轻量实体图构建双向索引，索引速度比GraphRAG快至多10倍。

[阅读原文](https://arxiv.org/abs/2505.24226)

## 内容

arXiv:2505.24226v5 Announce Type: replace
Abstract: Graph-based RAG methods such as GraphRAG achieve strong global understanding by constructing hierarchical entity graphs, yet their LLM-heavy indexing and pre-defined query workflows hinder efficient deployment. We propose E^2GraphRAG, a streamlined graph-based RAG framework that advances the empirical Pareto frontier of Efficiency and Effectiveness. In the indexing stage, E^2GraphRAG utilizes large language models to generate a hierarchical summary tree and lightweight NLP tools to construct an entity graph from document chunks, with bidirectional indexes linking entities and chunks for efficient lookup. In the retrieval stage, the graph structure filters related entities, while the bidirectional indexes map these entities to their corresponding chunks, supporting an adaptive mechanism that dynamically switches between local and global modes. Experiments on three long-document QA datasets with two backbone models show that E^2GraphRAG achieves up to 10 times faster indexing than GraphRAG while maintaining comparable QA performance, improving the observed indexing efficiency--QA effectiveness frontier under the evaluated settings. Our code is publicly available at https://github.com/YiboZhao624/E-2GraphRAG.
