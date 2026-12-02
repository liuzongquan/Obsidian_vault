---
title: "MultiGlobeQA: A Multilingual and Globally Diverse Benchmark for Geospatial Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.03882"
tags: ["MultiGlobeQA", "地理空间推理", "多语言基准"]
---

# MultiGlobeQA: A Multilingual and Globally Diverse Benchmark for Geospatial Reasoning

发布46060条问答、覆盖201个国家与17种语言的地理空间推理基准，发现LLM在网格索引与形状计算类任务上显著失分。

[阅读原文](https://arxiv.org/abs/2608.03882)

## 内容

arXiv:2608.03882v3 Announce Type: replace-cross
Abstract: Geospatial reasoning, i.e., computing distances, containment, and other spatial relations over real-world entities, is central to navigation and logistics, yet large language models (LLMs) struggle with the required geometric and topological computation despite considerable geographic knowledge. Existing benchmarks localize these failures only partially: they are synthetic or small-scale, largely monolingual, and offer limited control over geographic coverage. We introduce MultiGlobeQA, a multilingual benchmark of 46,060 question-answer pairs spanning 14 spatial-function families and 15 answer formats, with execution-based ground truth over three knowledge graphs. It covers 201 countries and territories via income- and density-stratified sampling, with parallel questions in English and 16 additional high- and low-resource languages. Across parametric, reasoning, and agentic settings, LLMs collapse on tasks requiring grid indexing and shape computation, while topological relations and directions fare best. Retrieval and tool use yield considerable gains, yet performance plateaus near two thirds even with gold facts, indicating that computation is the bottleneck. Even a frontier model leaves more than a quarter of a subset without a correct answer. With gold facts, all models also lag on low-income regions, a gap that gold facts widen.
