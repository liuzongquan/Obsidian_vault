---
title: "The Score Is Not the Structure: Brain Alignment and Cross-Lingual Transfer"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.03827"
tags: ["脑对齐", "跨语言迁移", "相似度指标"]
---

# The Score Is Not the Structure: Brain Alignment and Cross-Lingual Transfer

指出相似度分数可能高估模型与大脑或跨语言的结构一致性，去除对应结构或打乱目标后分数仍可达相当水平。

[阅读原文](https://arxiv.org/abs/2610.03827)

## 内容

arXiv:2610.03827v3 Announce Type: replace
Abstract: Similarity scores are often offered as evidence that a model shares structure with the brain or across languages. We ask what such a score reads when that structure is removed, or when the instrument measuring it does not work, in two settings. Across seventeen languages, a grammaticality probe transfers worse between more distant languages (r = -0.66). But the probe's own accuracy falls along the same axis and is at chance in four languages, four of the five most distant. Dropping them halves the explained variance, and because it also narrows the range of distances, the design cannot say how much of the gradient is the instrument. Counting the 272 language pairs as independent gives p = 0.0006 for a steering effect that is null when the seventeen languages are the unit (p = 0.155). In brain alignment, a training objective raises a language model's similarity to fMRI responses from 0.10 to 0.34 (reliability ceiling 0.54), yet targets with the brain correspondence destroyed still reach 0.31. A shuffled target scores about k/n against the real one, for rank k and n sentences, a baseline that can be computed before any model is trained. Both interventions work, yet we detect no distance-graded steering effect and no syntactic benefit from alignment. Before reading a correspondence score, measure how much of it survives without the correspondence.
