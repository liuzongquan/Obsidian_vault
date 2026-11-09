---
title: "FindLink: Learning to Assess Scientific Connections from Source-Grounded Premises"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02545"
tags: ["FindLink", "GI-TraceBench", "科学推理"]
---

# FindLink: Learning to Assess Scientific Connections from Source-Grounded Premises

构建胃肠肿瘤10282题的基准，FindLink用前提锚定加结构化推理把宏平均分从67.95提至87.25。

[阅读原文](https://arxiv.org/abs/2611.02545)

## 内容

arXiv:2611.02545v3 Announce Type: replace
Abstract: Scientific discovery from the literature requires assessing connections among findings obtained under different study conditions. Source attribution makes individual findings traceable, but does not determine what they jointly support. We introduce GI-TraceBench, a benchmark of 10,282 questions in gastrointestinal oncology that unifies provenance question answering, knowledge discovery, and hypothesis evaluation through shared Paper, Claim, and Evidence Span records. We further propose FindLink, a two-stage framework for provenance-grounded scientific reasoning. Premise Grounding constructs source-bound premises with explicit study context and support status. Structured Reasoning organizes these premises into support plans that represent both supported relations and unresolved conditions, then generates evidence-conditioned answers using deterministic compiler feedback. The compiler verifies structural and source-binding consistency, but does not assess scientific entailment. On the 1,545-question fixed-evidence test set, FindLink improves the balanced family macro score from 67.95 to 87.25 over direct supervised fine-tuning of the same backbone. A retrained variant without Structured Reasoning achieves slightly higher premise-identifier F1, but substantially lower relation and evidence-sufficiency F1. These results indicate that scientific reasoning requires not only identifying grounded premises, but also assessing what connections those premises support.
