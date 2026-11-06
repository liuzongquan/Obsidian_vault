---
title: "Bidirectional Centered Score Matching for Discrete Diffusion Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04279"
tags: ["BCSM", "扩散蒸馏"]
---

# Bidirectional Centered Score Matching for Discrete Diffusion Distillation

提出双向中心化得分匹配BCSM，将离散扩散蒸馏复杂度降至O(K)，单步推理最多减少6倍NFE。

[阅读原文](https://arxiv.org/abs/2611.04279)

## 内容

arXiv:2611.04279v2 Announce Type: replace
Abstract: Discrete diffusion models with parallel decoding are often distilled using token-wise KL objectives. Although token-wise KL exactly matches the corresponding product-form block distributions, its probability-space optimization geometry and teacher-only candidate truncation may provide insufficient supervision under aggressive few-step distillation. Concrete Score Matching (CSM) provides an alternative within-position objective by aligning relative logit geometry, but its complete pairwise form incurs \mathcal{O}(|\mathcal{V}|^2) complexity. We propose Bidirectional Centered Score Matching (BCSM), an efficient within-position distillation objective that constructs an \mathcal{O}(K) bidirectional active set, reduces pairwise comparisons to \mathcal{O}(K^2), and factorizes them into an \mathcal{O}(K) objective. We further introduce cross-timestep transition alignment. Experiments demonstrate strong quality--efficiency trade-offs, including up to 6\times NFE reduction with a 16.9\% relative HumanEval gain and a 15.1\% relative MMMU gain at single-step inference.
