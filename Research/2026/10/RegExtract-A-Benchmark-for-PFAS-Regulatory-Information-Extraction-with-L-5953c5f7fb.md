---
title: "RegExtract: A Benchmark for PFAS Regulatory Information Extraction with LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 70
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15103"
tags: ["RegExtract", "PFAS法规", "信息抽取"]
---

# RegExtract: A Benchmark for PFAS Regulatory Information Extraction with LLMs

发布PFAS法规结构化信息抽取基准RegExtract，含488个标注字段实例。

[阅读原文](https://arxiv.org/abs/2610.15103)

## 内容

arXiv:2610.15103v1 Announce Type: new
Abstract: Extracting structured information from regulatory documents is a critical but challenging task. Relevant facts are scattered across long, legally dense texts, and traceability of extracted facts to their source is essential for verification. With increasing awareness of the environmental and health impacts of per- and polyfluoroalkyl substances (PFAS), regulatory documents have expanded significantly, varying in scope and product relevance, making interpretation challenging for manufacturers and policymakers. We introduce RegExtract, a benchmark for structured information extraction from PFAS regulatory documents, comprising 488 human-annotated field instances across 20 US state documents and 46 regulations. Each field instance includes a value and a provenance entry, yielding 976 entries in total. We define a typed, multi-field schema targeting key elements such as material definitions, permitted uses, and product exemptions, and propose provenance-aware evaluation metrics tailored to regulatory text. Through experiments with open- and closed-source LLMs across prompting strategies, document condensing methods, and schema partitioning approaches, we find that document identification fields remain challenging, and that field-specific few-shot examples improve extraction. This work lays the groundwork for AI tools for hazardous substance identification, question answering, and compliance monitoring. The code and data are available at https://github.com/IBM/PFAS-regulations.
