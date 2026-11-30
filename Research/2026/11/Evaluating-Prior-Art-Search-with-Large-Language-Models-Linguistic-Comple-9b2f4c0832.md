---
title: "Evaluating Prior Art Search with Large Language Models: Linguistic Complexity and Benchmark Challenges"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35201"
tags: ["专利检索", "基准评测", "MoZIP"]
---

# Evaluating Prior Art Search with Large Language Models: Linguistic Complexity and Benchmark Challenges

分析专利现有技术检索LLM评测，指出USPTO与MoZIP基准存在可利用的构造缺陷。

[阅读原文](https://arxiv.org/abs/2611.35201)

## 内容

arXiv:2611.35201v1 Announce Type: cross
Abstract: Recent advances in large language models (LLMs) have renewed interest in applying artificial intelligence (AI) to prior art search and other patent information retrieval tasks. While these models demonstrate impressive performance across many natural language processing (NLP) benchmarks, their effectiveness in the patent domain remains closely tied to the design and assumptions of the evaluation datasets on which they are tested. This paper argues that reported performance gains in patent retrieval often reflect benchmark construction choices rather than genuine improvements in retrieval capability or usefulness for patent professionals. We examine this issue through two case studies: the USPTO Explainable AI for Patent Professionals Kaggle challenge and the MoZIP multilingual benchmark for intellectual property. Our investigation of the USPTO challenge shows that extremely high scores can be achieved by exploiting weaknesses in query constraints, token counting, and model-dependent nearest-neighbor ground truth. A critical analysis of the MoZIP benchmark reveals similar concerns, including task formulations that diverge from real-world prior art search, reliance on model-induced relevance definitions, and the absence of strong retrieval baselines. Drawing on prior work in patent information retrieval, particularly the CLEF-IP collections, we emphasize the continued importance of benchmark design principles grounded in realistic workflows, transparent relevance judgments, and reproducible evaluation protocols. The findings highlight the risks of evaluating emerging technologies without adhering to established evaluation standards, even as the field rapidly adopts LLM-based methods.
