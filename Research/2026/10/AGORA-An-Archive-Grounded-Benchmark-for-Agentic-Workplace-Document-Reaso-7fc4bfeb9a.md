---
title: "AGORA: An Archive-Grounded Benchmark for Agentic Workplace Document Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.24526"
tags: ["AGORA", "文档推理", "Agent基准"]
---

# AGORA: An Archive-Grounded Benchmark for Agentic Workplace Document Reasoning

发布AGORA基准，362个问题配9664份文档3.72亿token，最强模型准确率仅59.4%。

[阅读原文](https://arxiv.org/abs/2606.24526)

## 内容

arXiv:2606.24526v2 Announce Type: replace
Abstract: Large language models are increasingly deployed as agents that reason over documents rather than answer from parametric knowledge. We study archive-grounded reasoning: locating sparse evidence across a large, messy collection of workplace files, reconciling inconsistent terminology, units, and time conventions, and computing an answer. Existing benchmarks address only parts of this setting and none jointly stresses archive-groundedness, agentic exploration, and cross-domain coverage. We introduce Agora, a benchmark pairing 362 questions with eight domain collections of 9,664 authentic documents and 372M tokens, far exceeding any model's context window, so agents must explore deliberately rather than scan exhaustively. Agora is built by an agentic pipeline combining cross-document task synthesis, leakage-preventing obfuscation, and difficulty filtering. Evaluating eight models, we find the task far from solved: even the strongest reaches only 59.4% accuracy, with notable variation across domains.
