---
title: "Reducing Logprob Without Causal Verification: Diagnosing SAE-Based PII Suppression in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04782"
tags: ["SAE", "PII抑制", "因果验证"]
---

# Reducing Logprob Without Causal Verification: Diagnosing SAE-Based PII Suppression in LLMs

指出仅用对数概率下降评估SAE特征干预会误判，36个案例中仅1例通过多指标框架，随机方向常优于选定特征。

[阅读原文](https://arxiv.org/abs/2611.04782)

## 内容

arXiv:2611.04782v1 Announce Type: new
Abstract: SAE-based feature-level interventions to suppress PII leakage in LLMs are primarily evaluated by log-probability reduction. We show that this criterion cannot distinguish feature specific suppression from a magnitude artifact: a direction-agnostic effect of sufficiently large activation perturbations. Across 36 (model, layer, PII type) cases, we compare selected SAE feature interventions with coherencematched random direction controls using logprob and rank-aware metrics. While 17 cases (47%) appear successful under logprob-only evaluation, only 1 case (2.8%) passes our multimetric framework. The rest reveal two failure modes: random directions outperform selected features, and feature selection collapse across PII types. These results indicate that existing evaluations cannot verify whether interventions target causal pathways of PII leakage. A 9,000 run causal mediation feasibility study corroborates this: the verifier separates candidates reliably, but correlation-selected candidates rarely pass it. We therefore propose a new research mission for NLP: causally grounded PII suppression through circuit-level localization and causal mediation analysis.
