---
title: "ReuScope: Auditing Data Reuse and Evaluation Sensitivity in Capsule Vision 2024"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41835"
tags: ["ReuScope", "数据复用审计", "评测敏感性"]
---

# ReuScope: Auditing Data Reuse and Evaluation Sensitivity in Capsule Vision 2024

提出数据复用与评测敏感性审计协议ReuScope，发现胶囊内镜挑战数据存在跨划分重叠，移除相关训练源后验证准确率由82.5%降至61.2%。

[阅读原文](https://arxiv.org/abs/2610.41835)

## 内容

arXiv:2610.41835v2 Announce Type: replace
Abstract: We develop ReuScope, a protocol for auditing data reuse and evaluation sensitivity, using Capsule Vision 2024 as a case study. It combines measurements of data relationships with two comparisons: changing the evaluation population while holding predictions fixed, and changing training data while holding evaluation fixed. Byte-identical files cross the public training-validation boundary, and all 41 Kvasir-Capsule recordings that contribute frames occur in both partitions. Shared source recordings establish cross-split overlap; missing cross-recording patient identifiers prevent counting unique shared patients. Across ten paired seeds, removing all training rows attributed to Kvasir-Capsule, plus five rows from other sources flagged as near-matches to it, lowers public-validation balanced accuracy from 82.5% to 61.2%. Evaluating the same fitted models on the validation rows of the other sources reverses the comparison: removal improves balanced accuracy by 1.38 percentage points. The public-validation drop measures sensitivity to source removal, not an amount of leakage-induced inflation. Matched controls show that sample size and class counts alone do not explain the observed score differences. An exploratory experiment removes the training neighbors of validation frames that have close training matches, or equally many distant training rows, and yields a difference-in-differences estimate, relative to matched unflagged frames, of -0.355 percentage points in true-class probability; the paired-t interval for accuracy spans zero. The resulting procedure distinguishes observed reuse from conditional performance sensitivity and specifies the population, class support and uncertainty unit for each conclusion.
