---
title: "RGDT-Bench: Benchmarking LLM Reasoning for Rule-Governed Decisions and Their Justifications"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.34455"
tags: ["规则决策", "理由完整性", "RGDT-Bench"]
---

# RGDT-Bench: Benchmarking LLM Reasoning for Rule-Governed Decisions and Their Justifications

发布RGDT-Bench评估规则治理决策及理由，发现正确回答中理由不完整平均40.2%。

[阅读原文](https://arxiv.org/abs/2609.34455)

## 内容

arXiv:2609.34455v2 Announce Type: replace
Abstract: We study reasoning in Rule-Governed Decision Tasks (RGDTs), where models apply external rules to case facts and justify decisions, as required in policy, contract, and compliance settings. Beyond deduction, RGDTs require interpreting rules and their applicability, assessing conditions from evidence, combining judgments under rules and exceptions, and providing checkable justifications. We introduce RGDT-Bench to evaluate both decisions and their stated grounds. It provides 202.1K condition-level supervision slots across four task tracks and eight task-probe combinations that vary access to supporting information. Label-blind extraction and deterministic checks assess warrant completeness, defined as the coverage and consistency of stated decision grounds against a case-specific reference. The benchmark attributes failures to four process layers (rule use, condition, evidence, and aggregation) and checks the final outcome. Among evaluable correct responses, warrant incompleteness averages 40.2% across six LLMs and the supported task-probe combinations. Such gaps pose potential safety risks and remain difficult to detect. Among correct answers, the best of eighteen existing evaluators achieves a task-averaged AUROC of 57.26% (random: 50%). A reward model trained with warrant supervision achieves 69.24%, exceeding the matched outcome-supervised baseline by 10.37 percentage points and the best existing evaluator by 11.98 points. The pointwise-trained score improves pairwise ranking and listwise selection on held-out RGDT tasks, with positive mean gains over the matched outcome-supervised baseline in the more demanding best-of-N transfer test. Together, these results support the value of RGDT-Bench's warrant supervision for RGDT reasoning.
