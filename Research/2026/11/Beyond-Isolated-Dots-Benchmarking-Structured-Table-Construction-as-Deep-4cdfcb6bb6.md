---
title: "Beyond Isolated Dots: Benchmarking Structured Table Construction as Deep Knowledge Extraction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2507.16271"
tags: ["AOE", "表格抽取", "长上下文"]
---

# Beyond Isolated Dots: Benchmarking Structured Table Construction as Deep Knowledge Extraction

提出长文档结构化表格抽取基准AOE，最佳模型仅42.7% Cell F1。

[阅读原文](https://arxiv.org/abs/2507.16271)

## 内容

arXiv:2507.16271v3 Announce Type: replace
Abstract: Large language models (LLMs) are increasingly expected to extract and synthesize structured information from complex real-world documents, yet they typically produce unstructured, hard-to-verify paragraph-style outputs. We introduce AOE (Arranged and Organized Extraction), a bilingual benchmark that evaluates LLMs' ability to distill long-form, multi-document inputs (64k to 1.8M tokens) into structured tables. AOE comprises 12 tasks across four domains (academic, financial, legal, and medical), each grounded in genuine analytical needs, with schema guidance provided to isolate extraction quality from formatting variance. We evaluate 12 frontier LLMs (both open-weight and proprietary) under four generation settings of increasing autonomy: direct full-document input, RAG-based retrieval, offline document-browsing agent, and online web-search agent. Even the best-performing model achieves only 42.7% Cell F1, and retrieval-augmented approaches often degrade rather than improve performance, revealing that structured extraction from long contexts remains a fundamental challenge - an "Area of Effect" (AOE) that impacts all tested systems.
