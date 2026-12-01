---
title: "BRIEF: An Evidence-Assessed Repair-Intent Interface for LLM-Based Program Repair"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38455"
tags: ["BRIEF", "程序修复", "修复意图"]
---

# BRIEF: An Evidence-Assessed Repair-Intent Interface for LLM-Based Program Repair

BRIEF把修复意图外化为可跨后端复用且先审后用的接口，在Defects4J 835个缺陷上正确修复数提升60.9%-333.9%。

[阅读原文](https://arxiv.org/abs/2611.38455)

## 内容

arXiv:2611.38455v1 Announce Type: cross
Abstract: Large language models (LLMs) have substantially advanced automated program repair (APR). Recent approaches further externalize pre-repair reasoning as diagnoses, plans, or repair hypotheses, but such guidance is typically consumed within the workflow that creates it and may be unsupported, incomplete, or inconsistent before patch generation begins. Repair intent should instead be reusable across repair backends and assessable before a backend acts on it.
We introduce BRIEF, an evidence-guided repair harness that externalizes repair intent as a backend-decoupled, evidence-assessed interface. BRIEF synthesizes natural-language documentation, failing tests, and code context into a structured Repair Plan capturing intended behavior, observed violations, repair requirements, target locations, and repair direction. A Plan Assessor checks the plan against its source evidence, and rejected plans are refined before use. Only an accepted plan is supplied to the backend; otherwise, the backend proceeds with its original repair procedure.
We evaluate BRIEF on all 835 bugs from 17 Defects4J projects using two repair backends, RepairAgent and ReinFix, and two LLMs, DeepSeek-V3.2 and GPT-6-Luna. Across all four configurations, BRIEF increases correct repairs by 117-197 bugs (relative gains of 60.9%-333.9%) and correctly repairs 86-206 bugs per configuration for which the corresponding baseline produces no plausible patch. Ablation results show that structuring the same evidence into a Repair Plan increases correct repairs from 127 to 216 (+70.1%), and assessment and refinement further increase them to 256 (+18.5%). Average per-bug cost decreases in three of four configurations, by as much as 60.1%, and repair iterations decrease in all four.
