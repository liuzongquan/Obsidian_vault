---
title: "VELD-QA: A Large-Scale Dataset for Visual Evidence Grounding and Question Answering in Long Documents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20964"
tags: ["VELD-QA", "长文档QA", "视觉证据"]
---

# VELD-QA: A Large-Scale Dataset for Visual Evidence Grounding and Question Answering in Long Documents

发布长文档视觉证据接地基准VELD-QA，含1.5万人工问答对与5859份PDF，发现定位正确后准确率峰值仅81.7%。

[阅读原文](https://arxiv.org/abs/2610.20964)

## 内容

arXiv:2610.20964v1 Announce Type: cross
Abstract: Existing long-document QA benchmarks rarely combine large-scale human-authored questions with detailed visual evidence annotations, limiting diagnosis of evidence localization and interpretation failures. We present VELD-QA, a large-scale benchmark for Visual Evidence grounding and question answering in Long Documents. It contains 15,000 fully human-authored question-answer pairs across 5,859 real-world PDFs totaling 372,445 pages, balancing chart, table, and complex-layout tasks. Human annotations identify supporting pages and evidence elements and describe cited visual content, enabling separate retrieval and interpretation evaluation. We evaluate nine vision-language models under four evidence settings and seven retrieval-augmented and agentic systems. Our analysis identifies bottlenecks in evidence localization and interpretation. Retrieval-based methods substantially underperform the oracle setting with ground-truth supporting pages; full-document access does not close the gap. Localization alone is insufficient: oracle accuracy peaks at 81.7%, highlighting persistent visual interpretation and reasoning challenges. Enriching inputs with our visual-element annotations narrows the performance gap by 17-24%, demonstrating value beyond evaluation and motivating data enrichment for multimodal document QA. Our code is available at https://github.com/oracle-samples/veld-qa.
