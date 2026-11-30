---
title: "CheXTemporal: A Dataset for Temporally-Grounded Reasoning in Chest Radiography"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.11304"
tags: ["CheXTemporal", "纵向推理", "Prog-JEPA"]
---

# CheXTemporal: A Dataset for Temporally-Grounded Reasoning in Chest Radiography

发布胸片时序推理数据集CheXTemporal及进展感知框架Prog-JEPA，用于进展分类与空间定位。

[阅读原文](https://arxiv.org/abs/2605.11304)

## 内容

arXiv:2605.11304v2 Announce Type: replace
Abstract: Chest radiograph interpretation requires temporal reasoning over prior and current studies, yet many vision-language models are trained on static image-report pairs and lack explicit supervision for modeling longitudinal change. We introduce CheXTemporal, a dataset for temporally grounded reasoning in chest radiography consisting of paired prior-current chest X-rays (CXRs) with finding-level temporal and spatial annotations. The dataset includes a five-class progression taxonomy (new, worse, stable, improved, resolved), localized spatial supervision, explicit spatial-temporal alignment, and multi-source coverage. In addition to our gold-standard evaluation set, we construct a large-scale silver dataset with automatically derived temporal and anatomical supervision for training progression-aware representations. Using these resources, we evaluate state-of-the-art vision-language CXR models on zero-shot progression classification. We further introduce Prog-JEPA, a progression-aware joint-embedding predictive framework built on VL-JEPA and trained on CheXTemporal silver annotations, and investigate alternative formulations of temporal supervision. Prog-JEPA achieves stronger progression classification performance than a supervised baseline and pretrained vision-language models on external benchmarks, while improving progression-specific spatial grounding under controlled text prompts.
