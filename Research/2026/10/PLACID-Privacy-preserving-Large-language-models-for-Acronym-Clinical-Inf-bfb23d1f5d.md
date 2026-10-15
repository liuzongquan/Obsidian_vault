---
title: "PLACID: Privacy-preserving Large language models for Acronym Clinical Inference and Disambiguation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.23678"
tags: ["临床缩写消歧", "端侧模型", "隐私保护"]
---

# PLACID: Privacy-preserving Large language models for Acronym Clinical Inference and Disambiguation

提出隐私保护级联流水线，用端侧2B-10B模型检测临床缩写并路由至生物医学模型扩展，检测准确率约0.988，扩展准确率提升至约0.81。

[阅读原文](https://arxiv.org/abs/2603.23678)

## 内容

arXiv:2603.23678v2 Announce Type: replace
Abstract: Large Language Models (LLMs) offer transformative solutions across many domains, but healthcare integration is hindered by strict data privacy constraints. Clinical narratives are dense with ambiguous acronyms, misinterpretation these abbreviations can precipitate severe outcomes like life-threatening medication errors. While cloud-dependent LLMs excel at Acronym Disambiguation, transmitting Protected Health Information to external servers violates privacy frameworks. To bridge this gap, this study pioneers the evaluation of small-parameter models deployed entirely on-device to ensure privacy preservation. We introduce a privacy-preserving cascaded pipeline leveraging general-purpose local models to detect clinical acronyms, routing them to domain-specific biomedical models for context-relevant expansions. Results reveal that while general instruction-following models achieve high detection accuracy (~0.988), their expansion capabilities plummet (~0.655). Our cascaded approach utilizes domain-specific medical models to increase expansion accuracy to (~0.81). This novel work demonstrates that privacy-preserving, on-device (2B-10B) models deliver high-fidelity clinical acronym disambiguation support.
