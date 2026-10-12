---
title: "H2Table: Hierarchical Hypergraph-Enhanced Large Language Models for Complex Table Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.01216"
tags: ["H2Table", "层次超图", "表格推理"]
---

# H2Table: Hierarchical Hypergraph-Enhanced Large Language Models for Complex Table Reasoning

提出H2Table，用层次嵌套超图表征复杂表格并设计超图编码器增强LLM表格推理，HiTab上平均提升22.88%。

[阅读原文](https://arxiv.org/abs/2609.01216)

## 内容

arXiv:2609.01216v2 Announce Type: replace
Abstract: Tables are ubiquitous across diverse domains, yet reasoning over them remains a significant challenge for modern large language models (LLMs). Current approaches typically linearize tables into sequences, inherently overlooking their intrinsic two-dimensional and hierarchical structure. To address this, we propose H2Table (Hierarchical Hypergraph-Enhanced Table Reasoning), a novel framework that represents complex tables as hierarchical nested hypergraphs. To process this representation, we design a tailored hypergraph encoder to facilitate message passing between hyperedges (headers) and nodes (cells), thereby perceiving the semantic entailment relationships between them within complex tables. Furthermore, we introduce a set of learnable query vectors acting as a lightweight bridge to extract representative structural embeddings from the encoder into the LLM. Experimental results demonstrate that our approach effectively handles complex table question answering tasks with hierarchical nested headers. Notably, on the HiTab dataset, H2Table achieves an average improvement of 22.88% over state-of-the-art baselines on highly complex tables with a nesting depth of four. Our code is available at: https://github.com/lila120/h2table.
