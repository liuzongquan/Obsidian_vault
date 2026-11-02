---
title: "RECITE: Revising Eligibility Criteria Incorporating Textual Evidence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41368"
tags: ["RECITE", "临床试验", "入组标准"]
---

# RECITE: Revising Eligibility Criteria Incorporating Textual Evidence

提出RECITE从方案修订文档自动挖掘并实施入组标准放宽，构建11913条实例并评测15种LLM配置。

[阅读原文](https://arxiv.org/abs/2610.41368)

## 内容

arXiv:2610.41368v1 Announce Type: new
Abstract: Overly restrictive eligibility criteria contribute to widespread enrollment failure in clinical trials, yet published recommendations for how specific criteria should be broadened remain disconnected from trial design at scale. We introduce RECITE (Revising Eligibility Criteria Incorporating Textual Evidence), a framework for automated discovery, extraction, and implementation of evidence-based eligibility criteria revisions. RECITE uses protocol amendment documents from ClinicalTrials.gov to construct a dataset of 11,913 curated instances across 5,735 trials, each pairing original criteria with documentary evidence and target revisions. We benchmark fifteen LLM configurations under truncated-to-context-window and retrieval-augmented generation conditions, on a 3,116-instance sample under an LLM-as-judge protocol validated against ten domain experts (judge vs. human quadratic-weighted Cohen's $\kappa\_{qw} = 0.694 \pm 0.096$). The best open-weight model, Gemma 2 9B, achieves $\kappa\_{qw}$-aligned ordinal score $3.0 \pm 0.9$ on a 0--4 scale (normalized 0.742) and the best closed-weight model, GPT-4o, reaches $3.0 \pm 0.8$ (normalized 0.745). Using an agentic literature discovery system, we then identified 44 paper--trial matches across five publications providing trial-design and EC-modification evidence. Our findings suggest that existing clinical knowledge can be operationalized into actionable trial design recommendations.
