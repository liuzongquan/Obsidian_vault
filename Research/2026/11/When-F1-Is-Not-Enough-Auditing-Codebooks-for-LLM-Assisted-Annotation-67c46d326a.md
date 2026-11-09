---
title: "When F1 Is Not Enough: Auditing Codebooks for LLM-Assisted Annotation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08846"
tags: ["代码本审计", "LLM标注", "混淆矩阵"]
---

# When F1 Is Not Enough: Auditing Codebooks for LLM-Assisted Annotation

论文提出上线前的代码本审计方法，用类级指标与混淆矩阵定位 LLM 标注错误来源，并有针对性地修订编码规则。

[阅读原文](https://arxiv.org/abs/2611.08846)

## 内容

arXiv:2611.08846v1 Announce Type: new
Abstract: Large language models (LLMs) are increasingly used for text annotation in social science, but standard performance metrics do not explain why errors occur. Low F1 may reflect limitations of the annotation system, defects in the written codebook, or inconsistency in reference labels. We propose a pre-deployment codebook audit for LLM-assisted annotation. The audit uses class-specific metrics and confusion matrices to identify problematic classes and boundaries, structured document-level review to attribute error sources, and targeted codebook revision followed by held-out evaluation. We apply the audit to two published multi-class codebooks from distinct domains. In both applications, the audit identifies under-specified or conflicting coding rules, and targeted revisions reduce the diagnosed errors on held-out data. Analyses with two LLM annotators show that some problematic boundaries and codebook revisions transfer across models, whereas other revision effects are annotator-specific. The results show that LLM annotation errors can help identify weaknesses in the written measurement instrument, not only in the model. Codebook auditing complements prompting, retrieval, and fine-tuning by clarifying whether persistent errors call for model improvement, codebook revision, or renewed scrutiny of reference labels.
