---
title: "Ensemble Methodology for Reference-Free Confidence Estimation in LLM-based Code Summarization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09846"
tags: ["COBOL摘要", "置信度估计", "LLM评审"]
---

# Ensemble Methodology for Reference-Free Confidence Estimation in LLM-based Code Summarization

提出无参考的LLM代码摘要正确性估计方法，用多模型一致性与LLM成对评审加校准聚合规则判断摘要质量。

[阅读原文](https://arxiv.org/abs/2611.09846)

## 内容

arXiv:2611.09846v1 Announce Type: new
Abstract: This paper describes an approach and use case to estimate the correctness of LLM-generated COBOL summaries without access to human-authored references. The core intuition is that inter-model agreement on semantics is informative about truth, and that an LLM-as-judge can provide higher-fidelity pairwise assessments than traditional string- or embedding-based metrics. We operationalise this intuition with (i) controlled summary generation from diverse models; (ii) a LLM evaluator that compares pairs of summaries and emits structured judgments; and (iii) a calibrated aggregation rule that combines supportive evidence while penalising only corroborated contradictions.
