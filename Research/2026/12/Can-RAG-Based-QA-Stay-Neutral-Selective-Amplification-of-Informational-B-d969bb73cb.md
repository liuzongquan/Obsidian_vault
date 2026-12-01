---
title: "Can RAG-Based QA Stay Neutral? Selective Amplification of Informational Bias over Politically Framed Sources"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38590"
tags: ["RAG偏见", "PoliFrameQA", "事实级基准"]
---

# Can RAG-Based QA Stay Neutral? Selective Amplification of Informational Bias over Politically Framed Sources

发布PoliFrameQA事实级基准，发现RAG系统会继承并选择性放大特定政治倾向来源的信息性偏差。

[阅读原文](https://arxiv.org/abs/2611.38590)

## 内容

arXiv:2611.38590v1 Announce Type: cross
Abstract: Informational bias arises when media articles selectively include or emphasize facts to shape readers' interpretations. This poses risks for retrieval-augmented generation (RAG) systems: when retrieved articles present divergent political leanings, it remains unclear whether RAG systems exhibit selective bias by inheriting or amplifying informationally biased facts from particular sources. We introduce PoliFrameQA, a fact-level benchmark for analyzing informational bias in RAG-based question answering. Each question is paired with articles from different political leanings. For every leaning we obtain a reference answer grounded in that leaning's article alone, decompose it into atomic facts, and annotate which of those facts reflect informationally biased framing. To scale annotation, we propose a two-stage pipeline for identifying informationally biased facts. Experiments on RAG systems with open- and closed-source LLMs show that these systems inherit informational bias and selectively amplify bias from certain political leanings, while general bias mitigation methods yield no Pareto improvements in the coverage-bias trade-off.
