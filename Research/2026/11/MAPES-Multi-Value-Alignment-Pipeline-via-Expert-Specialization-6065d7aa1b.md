---
title: "MAPES: Multi-Value Alignment Pipeline via Expert Specialization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27133"
tags: ["MAPES", "多价值观对齐", "专家特化"]
---

# MAPES: Multi-Value Alignment Pipeline via Expert Specialization

论文提出MAPES多价值观对齐范式，将监督分解为独立参数子空间的价值观专家再合并协调，在五项偏好基准上超过DPO变体。

[阅读原文](https://arxiv.org/abs/2611.27133)

## 内容

arXiv:2611.27133v1 Announce Type: new
Abstract: Aligning large language models (LLMs) with human preferences requires simultaneously satisfying multiple, often competing values. Existing preference optimization methods collapse these into a single implicit signal, and even multi-objective extensions optimize within a shared parameter space, leaving cross-value conflicts unresolved. We propose MAPES, a multi-value alignment paradigm in which conflict resolution is a first-class concern at every pipeline stage: it first decomposes supervision into value-specific experts trained in isolated parameter subspaces, then recomposes them via preference-aware value merging and a lightweight harmonization stage that aligns the merged model with the expert ensemble. Across five preference alignment benchmarks, MAPES outperforms strong direct preference optimization (DPO) variants and multi-objective baselines on the benchmark-level average, with no large degradation on GSM8K and GPQA; matched controls isolate the contribution of each stage.
