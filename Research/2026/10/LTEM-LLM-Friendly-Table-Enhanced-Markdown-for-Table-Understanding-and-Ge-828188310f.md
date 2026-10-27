---
title: "LTEM: LLM-Friendly Table-Enhanced Markdown for Table Understanding and Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29188"
tags: ["LTEM", "表格理解", "Markdown扩展"]
---

# LTEM: LLM-Friendly Table-Enhanced Markdown for Table Understanding and Generation

提出最小扩展的表格增强Markdown与1089表复杂度的STB基准，精度接近HTML且token更省。

[阅读原文](https://arxiv.org/abs/2610.29188)

## 内容

arXiv:2610.29188v2 Announce Type: replace
Abstract: Tables in real-world documents, including scientific papers, financial reports, and statistical summaries, frequently use merged cells, multi-level headers, and sectioned layouts. Yet the lightweight formats LLMs handle best (Markdown, CSV) cannot express these structures, while expressive formats (HTML, LaTeX) impose excessive token cost and parsing complexity. To enable systematic analysis of this trade-off, we introduce a taxonomy decomposing table structure into six atomic features (F1-F6) and corresponding complexity levels (L1-L6), and construct STB (Synthetic Table Benchmark), a controlled benchmark with 1,089 tables systematically distributed across complexity levels. Using this framework, we propose LTEM (LLM-friendly Table-Enhanced Markdown), a formally specified, minimal extension of Markdown that explicitly encodes spans and hierarchical headers. Experiments across five state-of-the-art LLMs show that LTEM achieves accuracy comparable to HTML, offers a favorable accuracy-token trade-off relative to HTML and LaTeX, and produces substantially fewer invalid responses than LaTeX; for table generation, LTEM is comparable to MultiMarkdown though HTML is best. We release our taxonomy, benchmark, and format specification to support future research on LLM-table interaction.
