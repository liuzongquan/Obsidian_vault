---
title: "TWIN-MoE: Two-stage Intra-Expert Imputation Network for Incomplete Multimodal Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24014"
tags: ["TWIN", "专家内插补", "缺失模态"]
---

# TWIN-MoE: Two-stage Intra-Expert Imputation Network for Incomplete Multimodal Learning

提出两阶段专家内插补框架TWIN，在四种缺失模态基准达SOTA且参数明显少于MoE类方法。

[阅读原文](https://arxiv.org/abs/2610.24014)

## 内容

arXiv:2610.24014v1 Announce Type: cross
Abstract: Recent Mixture-of-Experts (MoE) approaches address missing modalities either by routing each missingness pattern to a dedicated expert, which scales poorly as the number of modalities grows, or by imputing the missing modality from representations contributed by multiple experts, which requires a costly retrieval mechanism. We show that routing induces expert-conditioned representation neighborhoods and derive an imputation-error bound controlled by their local feature dispersion. When these expert-conditioned neighborhoods are more compact than the global representation space, intra-expert aggregation admits a tighter worst-case reconstruction bound than unconstrained global aggregation. Guided by this analysis, we propose TWIN, a two-stage intra-expert imputation framework. Pre-imputation generates a context-conditioned estimate in the encoder embedding space and radially soft-clips it using modality-specific statistics maintained in an observed FIFO queue, this ensures that the pre-imputed modality stays in empirically calibrated region of the target modality space. Post-imputation refines the missing representation after MoE by aggregating expert-conditioned observed representations within the same sample. Across four missing-modality benchmarks under natural, random, and asymmetric dropout protocols, TWIN achieves state-of-the-art performance while using substantially fewer parameters than competing MoE-based imputation methods.
