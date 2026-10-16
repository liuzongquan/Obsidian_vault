---
title: "EnsembleLink: Accurate Record Linkage Without Training Data"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.21138"
tags: ["EnsembleLink", "记录链接", "免训练"]
---

# EnsembleLink: Accurate Record Linkage Without Training Data

提出EnsembleLink，利用预训练语言模型无需标注数据实现高精度跨数据集记录链接。

[阅读原文](https://arxiv.org/abs/2601.21138)

## 内容

arXiv:2601.21138v3 Announce Type: replace
Abstract: Record linkage, the process of matching records that refer to the same entity across datasets, is essential to empirical social science but remains methodologically underdeveloped. Researchers treat it as a preprocessing step, applying ad hoc rules without quantifying the uncertainty that linkage errors introduce into downstream analyses. Existing methods either achieve low accuracy or require substantial labeled training data. I present EnsembleLink, a method that achieves high accuracy without any training labels. EnsembleLink leverages pre-trained language models that have learned semantic relationships (e.g., that "South Ozone Park" is a neighborhood in "New York City" or that "Lutte ouvriere" refers to the Trotskyist "Workers' Struggle" party) from large text corpora. On benchmarks spanning city names, person names, organizations, multilingual political parties, and bibliographic records, EnsembleLink matches or exceeds methods requiring extensive labeling. The method runs locally on open-source models, requiring no external API calls, and completes typical linkage tasks in minutes.
