---
title: "Schema-Guided LLM Verification and Conflict Resolution between LLM-Based and Data-Driven Causal Discovery"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37328"
tags: ["因果发现", "LLM-CR", "冲突消解"]
---

# Schema-Guided LLM Verification and Conflict Resolution between LLM-Based and Data-Driven Causal Discovery

提出LLM-CR混合因果发现框架，融合schema引导的LLM图与数据驱动图，并用不确定性冲突评分裁决分歧边。

[阅读原文](https://arxiv.org/abs/2611.37328)

## 内容

arXiv:2611.37328v1 Announce Type: new
Abstract: Learning causal structure from observational data requires more than statistical association. Data-driven causal discovery methods can recover unsupported edges when their assumptions are violated, or samples are limited. Large language models (LLMs) can interpret variable semantics but may produce judgments unsupported by the data. We introduce LLM-based conflict resolution (LLM-CR), a hybrid causal discovery framework that reconciles these complementary sources of evidence. LLM-CR separately constructs a schema-guided, verified LLM graph and a data-driven causal graph, retains agreed edges, and evaluates disputed directions using an uncertainty-aware conflict-resolution score that combines statistical fit, nonlinear dependence evidence, and an LLM prior calibrated by semantic entropy. It further revisits plausible missing edges while preserving acyclicity. We evaluate LLM-CR on five primary causal-structure benchmarks, one auxiliary benchmark treated as potentially contaminated (Sachs), and one clinical prediction dataset derived from MIMIC-IV. Extensive experiments show that LLM-CR generally improves causal structure recovery over data-driven, LLM-only, and hybrid baselines, while producing useful causal graphs for downstream clinical prediction.
