---
title: "Semantic Layer Induction from Raw Telemetry via Hierarchical LLM and RAG Abstraction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.19615"
tags: ["语义层归纳", "原始遥测", "LLM+RAG"]
---

# Semantic Layer Induction from Raw Telemetry via Hierarchical LLM and RAG Abstraction

提出从原始日志自动构建业务语义层的端到端框架，语义质量评分由50升至80以上，降低80%维护成本并过滤74%噪声。

[阅读原文](https://arxiv.org/abs/2609.19615)

## 内容

arXiv:2609.19615v2 Announce Type: replace-cross
Abstract: Modern applications generate massive volumes of raw telemetry data, but translating those noisy, heterogeneous event streams into actionable business insights remains a fundamental challenge. Data engineers and analysts expend substantial effort reconciling semantic discrepancies, hand-crafting parsing logics, and maintaining fragile mappings between raw data and business KPIs. In this paper, we present an end-to-end framework that fully automates the construction of a business semantic layer from application raw logs. Our approach introduces a two-stage semantic abstraction: first, high-level business features are identified via LLM inference augmented with domain-specific industry knowledge; second, fine-grained business nodes are derived through a structured pipeline comprising data refinement, hybrid retrieval, multi-stage filtering, semantic clustering, and canonical naming. Evaluation on production-scale telemetry demonstrates that our system improves human-assessed semantic quality from 50 to 80+ on a 100-point scale, reduces maintenance effort by 80%, filters out 74% of noise, and achieves 0.87 Cohen's kappa via an integrated LLM-as-Judge evaluation, enabling continuous, scalable quality assurance. Overall, our work distinguishes itself from prior work by addressing the novel problem of business semantic layer induction from raw telemetry, operating without labeled training data or manual rule engineering.
