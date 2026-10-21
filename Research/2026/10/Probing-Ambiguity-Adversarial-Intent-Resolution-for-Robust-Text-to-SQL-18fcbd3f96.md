---
title: "Probing Ambiguity: Adversarial Intent Resolution for Robust Text-to-SQL"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24248"
tags: ["Text-to-SQL", "意图澄清", "歧义消解"]
---

# Probing Ambiguity: Adversarial Intent Resolution for Robust Text-to-SQL

提出多Agent框架AIR主动探测歧义并生成澄清问题，AMBROSIA仅schema上下文中F1达0.679，优于IntentRL的0.618。

[阅读原文](https://arxiv.org/abs/2610.24248)

## 内容

arXiv:2610.24248v1 Announce Type: cross
Abstract: Text-to-SQL systems typically assume a one-to-one mapping between natural-language queries and correct SQL translations. In practice, however, many queries are inherently ambiguous, admitting multiple valid interpretations that yield distinct outputs. We introduce Adversarial Intent Resolution (AIR), a multi-agent framework that actively probes and resolves such ambiguity without any task-specific training. AIR first constructs competing interpretations, verifies through SQL execution that they produce genuinely different results, and generates targeted clarification questions grounded in the observed data differences. Evaluating on leading benchmarks for ambiguous questions, AIR demonstrates strong performance, efficiency, and robust cross-benchmark transferability. On the AMBROSIA benchmark under schema-only context, a realistic production setting where exposing the full database is infeasible, AIR outperforms IntentRL, the state-of-the-art reinforcement learning model, across all metrics (e.g., F1 0.679 vs. 0.618). Crucially, AIR exhibits only ~7% performance degradation without the full database, compared to ~20% for IntentRL. On the AmbiQT benchmark, where ambiguity arises from schema design rather than linguistic structure, AIR achieves higher F1 under both context settings without any benchmark-specific adaptation.
