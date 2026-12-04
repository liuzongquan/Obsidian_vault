---
title: "TRACE: An Auditable LLM-Guided Composition Design System for Ultrahigh-Temperature Alloys"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04440"
tags: ["TRACE", "高温合金", "LLM文献抽取"]
---

# TRACE: An Auditable LLM-Guided Composition Design System for Ultrahigh-Temperature Alloys

提出文献驱动的Mo-Si-B合金成分设计系统TRACE，文献约束使筛选通过率提升3.38倍，15个候选经LLM审计推进6个。

[阅读原文](https://arxiv.org/abs/2612.04440)

## 内容

arXiv:2612.04440v1 Announce Type: cross
Abstract: Composition design for ultrahigh-temperature alloys still relies largely on trial and error within vast composition spaces. Differences in test conditions, material states, and characterization methods across studies hinder the translation of published findings into practical design guidance. Here we present TRACE, a literature-based system for designing Mo-Si-B-based ultrahigh-temperature alloys. TRACE converts heterogeneous literature evidence into composition-property rules linked to their sources. The rules bound the candidate space, and a CALPHAD-based composition screen precedes the scoring of oxidation resistance and room-temperature toughness. Language models extract evidence and audit the shortlist, whereas all other steps follow predefined numerical procedures. TRACE sampled 50,000 of the $3.08 \times 10^{7}$ compositions in the Super MoSiBTiC design space and selected 15 candidates for audit. In a four-way ablation study, the literature-derived design space achieved a screening pass rate 3.38 times that of the same space without the literature-derived bounds. The ranking reproduced the known trade-off between oxidation resistance and room-temperature toughness. Only one of the 15 candidates had positive point-estimate support for both properties. The language-model audit, run ten times per candidate and aggregated by majority rule, advanced six candidates and held nine. TRACE is being piloted at Tohoku University, where the first three advanced candidates have been arc-melted and homogenized alongside a reference alloy.
