---
title: "Unlocking Criminal Court Decisions: Flexible Information Extraction for Empirical Legal Research"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03051"
tags: ["法律信息抽取", "判决书", "LLM流水线"]
---

# Unlocking Criminal Court Decisions: Flexible Information Extraction for Empirical Legal Research

提出可迭代标注指令驱动的LLM法律信息抽取流程，在酒驾等两类交通犯罪判决上验证。

[阅读原文](https://arxiv.org/abs/2611.03051)

## 内容

arXiv:2611.03051v1 Announce Type: cross
Abstract: Criminal verdicts contain descriptions of criminal behavior that can support quantitative legal research, but structuring them requires attributes and extraction rules that cannot always be fully specified in advance. We present an LLM-based pipeline that builds a structured dataset through attribute exploration, text span extraction, and value normalization, guided by annotation instructions that legal experts can refine. We evaluate it on two traffic offenses: driving under the influence (DUI) and driving despite a ban (DDB). For DUI, revising the instructions was associated with higher extraction accuracy (from 52% to 70% of correctly extracted values) and higher agreement between human annotators. Repeated runs of the same model agreed with each other more than with the gold annotations, showing that consistent output is not necessarily correct, while disagreement between annotators and between models helped reveal unclear instructions. For DDB, where the instructions defined fixed categories and output formats, agreement was high for most attributes.
