---
title: "Self-Evolving Dual-Role Deliberation for Medication Recommendation from Clinical Records"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18615"
tags: ["SEMPA", "用药推荐", "MIMIC-IV"]
---

# Self-Evolving Dual-Role Deliberation for Medication Recommendation from Clinical Records

论文提出SEMPA双角色辩论框架用于用药推荐，在100例MIMIC-IV上F1 0.7295，DDI率0.0172。

[阅读原文](https://arxiv.org/abs/2611.18615)

## 内容

arXiv:2611.18615v1 Announce Type: new
Abstract: Recommending medications from electronic health records (EHRs) is a safety-critical task that demands therapeutic coverage, explicit safety constraints, traceable justification, and continual adaptivity. Supervised neural models freeze at deployment and cannot reason about new phenotypes, while existing LLM pipelines are single-pass and lack a cross-case improvement loop. We propose SEMPA, a training-free agentic framework that couples a Proposer with a Critic in multi-round adversarial deliberation, grounds candidates with molecular-aware retrieval, contrastively evolves both agents' natural-language policies under a semantic-anchor constraint, and enforces rule-based DDI and contraindication checks. On 100 MIMIC-IV encounters, SEMPA reaches 0.3116 Jaccard, 0.7295 F1, and a 0.0172 DDI rate, improving F1 by 57.7% and cutting DDI by 77.5% over the strongest supervised baseline. Two LLM judges rank SEMPA highest, and six-backbone studies confirm that gains derive from the framework rather than a specific model.
