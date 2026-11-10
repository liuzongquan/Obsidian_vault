---
title: "LG-Bench: A Graph-Structured Evaluation Benchmark for Life Sciences"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.26787"
tags: ["LG-Bench", "图结构评测", "生命科学"]
---

# LG-Bench: A Graph-Structured Evaluation Benchmark for Life Sciences

LG-Bench构建逾万题的生命科学图结构基准，提出全局一致性与知识均衡两项指标。

[阅读原文](https://arxiv.org/abs/2610.26787)

## 内容

arXiv:2610.26787v2 Announce Type: replace
Abstract: Traditional evaluation benchmarks reduce inherently interconnected scientific knowledge in life sciences into flat lists of questions, disregarding the underlying topological structure of the knowledge. We introduce LG-Bench, the first graph-structured benchmark for life sciences, featuring over 10,000 high-quality multiple-choice questions across medicine, biology, and chemistry. Our approach constructs a weighted evaluation graph using bidirectional matching and semantic similarity algorithms, where nodes represent questions and edge weights capture their semantic relationships. Leveraging this graph topology, we design two novel evaluation metrics. The Global Coherence Score (GCS) measures a model's consistency within semantically related neighborhoods, while Knowledge Balance Score (KBS) analyzes how model errors are distributed across the graph to reveal conceptual blind spots. LG-Bench facilitates fine-grained comparison of LLMs by surfacing differences in conceptual coherence and patterns of knowledge organization across models. Our framework shifts the evaluation paradigm from flat accuracy metrics to structure-aware analysis, offering a new lens for diagnosing and improving LLM performance in the life sciences domain.
