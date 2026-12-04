---
title: "Dissociating word retrieval from semantic control in lesioned language models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02466"
tags: ["Qwen3-30B-A3B", "语义失语", "模型损毁"]
---

# Dissociating word retrieval from semantic control in lesioned language models

论文对 MoE 语言模型做组件损毁，分离出词汇提取与语义选择两类可分的受损机制。

[阅读原文](https://arxiv.org/abs/2612.02466)

## 内容

arXiv:2612.02466v2 Announce Type: replace
Abstract: Semantic dementia (SD) and stroke-induced semantic aphasia (SA) impair the same semantic tasks with opposite clinical markers: SD impairs rare words most, whereas SA impairs choices against strong semantic distractors. Whether clinical markers separate lost conceptual knowledge from impaired access remains unresolved. We lesioned a pretrained mixture-of-experts language model (Qwen3-30B-A3B-Instruct-2507) with no built-in division of labor, so we knew exactly what we damaged. Using only these two contrasts on screening items, we localized two disjoint component sets and evaluated sealed held-out items against matched random sets. Disabling seven late-layer experts and one attention head selectively lowered the probability of rare target names from definitions without detectable loss in word-to-definition comprehension, and increased reliance on initial-letter cues, consistent with impaired word retrieval rather than degraded concepts. Disabling four middle-layer attention heads selectively impaired choices against strong distractors and, where the model generates its answer, raised misleading-cue cost, barely changing valid-cue benefit, consistent with impaired response selection. An exploratory check on Phi-3.5-MoE reproduced the naming-versus-comprehension profile but not the choice profile. Neither lesion reproduced the larger cue benefit, associative naming errors, or contextual-diversity effect of SA, or the cross-task concept failure and poor cue recovery of SD. Among middle-layer lesions that impaired naming, only one optimized toward a shared conceptual store weakly induced cross-task failure, while cues still recovered naming. In this model, word retrieval and response selection emerge in separable components, a naming frequency effect and cue benefit arise without conceptual loss, and neither deficit produced cross-task failure with poor cue recovery.
