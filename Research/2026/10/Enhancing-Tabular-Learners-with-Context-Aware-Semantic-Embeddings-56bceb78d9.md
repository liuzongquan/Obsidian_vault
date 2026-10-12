---
title: "Enhancing Tabular Learners with Context-Aware Semantic Embeddings"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.03565"
tags: ["CASE", "表格语言模型", "语义嵌入"]
---

# Enhancing Tabular Learners with Context-Aware Semantic Embeddings

提出CASE框架，用预填KV缓存的Gemma表格语言模型为表格学习器提供上下文语义嵌入。

[阅读原文](https://arxiv.org/abs/2608.03565)

## 内容

arXiv:2608.03565v2 Announce Type: replace
Abstract: While modern tabular learners excel at capturing statistical patterns, they frequently operate in a semantic vacuum, treating textual features as discrete symbols, ignoring the rich semantics inherent in feature names or cell entries. We propose CASE (Context-Aware Semantic Embeddings), a novel framework that bridges the gap between the semantic understanding of Large Language Models (LLMs) and the statistical capabilities of tabular learners. Unlike existing methods that embed rows in isolation, CASE utilizes a contextualization strategy: we pre-fill the KV cache of a custom-trained Gemma 3-based Tabular Language Model with a representative sample of rows to establish a persistent anchor of the dataset's semantics. This ensures that generated row embeddings are dynamically contextualized, resolving semantic ambiguities and anchoring representations in domain-specific context. Our experiments across several benchmarks (CARTE, TextTab, and TabArena) demonstrate that CASE substantially improves the performance of tabular learners on semantically rich datasets, particularly in low-data regimes.
