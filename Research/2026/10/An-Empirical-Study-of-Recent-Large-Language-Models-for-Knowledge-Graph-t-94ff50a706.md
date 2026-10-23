---
title: "An Empirical Study of Recent Large Language Models for Knowledge Graph to Text Generation on Standard Benchmarks"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31529"
tags: ["KG-to-text", "图接地评测", "LLM基准"]
---

# An Empirical Study of Recent Large Language Models for Knowledge Graph to Text Generation on Standard Benchmarks

在标准基准上对比近期LLM与微调编码器-解码器，提示模型在图接地指标上矛盾与三元组遗漏更少。

[阅读原文](https://arxiv.org/abs/2610.31529)

## 内容

arXiv:2610.31529v1 Announce Type: new
Abstract: Knowledge graph-to-text (KG-to-text) generation verbalizes a set of knowledge graph triples into fluent natural language. While fine-tuned encoder-decoder models have long been the standard approach, recent LLMs are becoming increasingly competitive. We benchmark recent LLMs against fine-tuned encoder-decoder models, using reference-based metrics and graph-grounded reference-free LLM-based evaluation validated against human annotations. We observed that recent LLMs substantially narrow, and in several settings close, the gap with fine-tuned models on reference-based metrics, while performing better on graph-grounded metrics. LLM-based evaluation scores show limited correlation with reference-based metrics, suggesting that the two approaches capture different aspects of generation quality. Graph-grounded evaluation reveals that prompted models produce fewer contradictions and triple omissions than fine-tuned models, and these errors increase more rapidly with graph size for fine-tuned models, highlighting differences between the two approaches that reference-based metrics may not fully capture.
