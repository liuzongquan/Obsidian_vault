---
title: "AWARE-FX: Auditable measurement of corporate foreign-exchange hedging disclosure"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.27611"
tags: ["AWARE-FX", "外汇对冲披露", "弱监督"]
---

# AWARE-FX: Auditable measurement of corporate foreign-exchange hedging disclosure

提出AWARE-FX弱监督框架构建可审计的企业外汇对冲披露指标，覆盖24909个香港公司年度样本并比较FinBERT等模型。

[阅读原文](https://arxiv.org/abs/2607.27611)

## 内容

arXiv:2607.27611v2 Announce Type: replace
Abstract: Corporate annual reports describe hedging through transactional, policy, accounting, and explicit non-use language. This study presents AWARE-FX, the foreign-exchange application of the Auditable Weak-supervision and Aggregation framework, for constructing traceable firm-year disclosure measures. Professional-source retrieval, evidence-state rules, channel classifiers, and top-three aggregation link each score to supporting passages. The application covers 24,909 Hong Kong firm-years from 2008-2025 and 543,527 candidate snippets. Evaluation combines weak-label held-out tests, three-seed encoder comparisons, a 2023-2025 temporal test, calibration diagnostics, selective prediction, and a stratified 300-snippet audit coded by one researcher. The paired temporal tests do not detect statistically significant differences between FinBERT and ModernBERT. The negation-aware lexicon has higher broad-task audit F1 than strict-gate FinBERT and Qwen3-8B, demonstrating that learned models do not uniformly improve on domain rules. At 80% temporal coverage, retained-sample F1 increases by 0.050-0.077, although the study does not measure human review time or deployment impact. Reproducible Qwen3-8B results show substantial variation across evidence channels. Linked exposure associations provide exploratory external validation, with sensitivity to the multiple-testing family. The scores measure detected hedging disclosure rather than hedge notional or causal effectiveness. The contribution is an evaluated measurement workflow with inspectable evidence and explicit validation limits. Independent duplicate annotation and retrieval-recall assessment remain necessary for stronger reliability claims.
