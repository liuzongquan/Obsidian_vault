---
title: "Towards Diagnostic Feedback for Related Work Writing: A Span-Level Benchmark"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38499"
tags: ["Related Work", "跨度级评测", "学术写作"]
---

# Towards Diagnostic Feedback for Related Work Writing: A Span-Level Benchmark

构建Related Work写作问题的跨度级基准，含137篇文档395个人工跨度与1100个合成跨度。

[阅读原文](https://arxiv.org/abs/2611.38499)

## 内容

arXiv:2611.38499v1 Announce Type: new
Abstract: The Related Work section is central to academic writing, yet prior work has largely focused on generation and citation classification rather than the analysis of writing issues within the text. To support model evaluation in this setting, we formulate span-level error detection for Related Work sections and introduce a taxonomy of four categories: Format, Unsupported Claim, Coherence, and Lacks Synthesis. We construct an annotated dataset from NLPeer with 137 documents and 395 spans, and generate 1,100 synthetic training spans using GPT-5. Using this dataset, we benchmark prompting-based baselines and encoder models for detecting writing issue spans, alongside a citation-aware post-processing pipeline for short Unsupported Claim spans. Encoder models outperform prompting approaches in span localization, while prompting methods tend to identify broad regions without precise boundaries. We also find that synthetic spans match real spans structurally but show reduced lexical diversity, affecting boundary alignment. Our work provides a benchmark dataset and empirical analysis for automated evaluation of Related Work writing quality, which we make publicly available. The data and code used in this study can be found at github.com/AerdnaNami/Towards-Diagnostic-Feedback.
