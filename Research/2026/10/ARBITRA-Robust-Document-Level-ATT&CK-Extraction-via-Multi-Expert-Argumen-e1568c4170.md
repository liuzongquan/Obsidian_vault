---
title: "ARBITRA: Robust Document-Level ATT&CK Extraction via Multi-Expert Argumentation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39433"
tags: ["ARBITRA", "ATT&CK抽取", "论证框架"]
---

# ARBITRA: Robust Document-Level ATT&CK Extraction via Multi-Expert Argumentation

提出ARBITRA用多角色LLM专家与双极论证框架抽取ATT&CK，对抗扰动下精度退化减半。

[阅读原文](https://arxiv.org/abs/2610.39433)

## 内容

arXiv:2610.39433v1 Announce Type: new
Abstract: Cyber threat intelligence (CTI) reports describe adversary behavior in natural language, but converting them into structured MITRE ATT&CK mappings remains difficult: existing methods decompose reports to sentence-level granularity for extraction, while modern LLMs can work with full reports in a single pass but with noticeable performance degradation. We present ARBITRA, which orchestrates multiple role-specialized LLM experts that propose candidate ATT&CK entities from the full report, which are then verified through a per-candidate quantitative bipolar argumentation framework (QBAF) grounded in document evidence and rationales. We additionally construct reasoning-specialized corpora for fine-tuning so experts can act as effective participants during this verification process. Across ATT&CK extraction benchmarks, ARBITRA reaches a stronger precision-oriented operating point than sentence-level pipelines, recent LLM-based extraction systems, and frontier models including GPT-5.5. Under adversarial perturbations simulating conflicting TTP statements, cross-report contamination, and semantic poisoning, ARBITRA limits mean precision degradation to roughly half that of frontier-model baselines for a more robust extraction.
