---
title: "Why ML-based cough models do not generalize: a systematic cross-dataset evaluation for tuberculosis screening"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.25846"
tags: ["咳嗽音频", "结核筛查", "跨数据集泛化"]
---

# Why ML-based cough models do not generalize: a systematic cross-dataset evaluation for tuberculosis screening

跨三数据集评估咳嗽结核筛查模型，外部ROC-AUC常低于0.6，表征按录音设备聚簇。

[阅读原文](https://arxiv.org/abs/2608.25846)

## 内容

arXiv:2608.25846v2 Announce Type: replace-cross
Abstract: Cough acoustics are promising for non-invasive tuberculosis (TB) screening, yet whether machine learning (ML) models capture disease-related acoustics or artifacts of data collection remains unresolved. We evaluated the cross-dataset generalizability of classical ML and deep learning (DL) cough-based TB classifiers across three independent datasets. Despite moderate within-dataset performance (ROC-AUC up to $0.76 \pm 0.06$), both pipelines fail to generalize, with external performance frequently below 0.6, indicating a possible limitation of the data. We further observed that audio representations are organized by recording device and dataset rather than TB status, predicted TB probability tracks country-level prevalence in CODA, and device mismatch degrades transfer while device-diverse training improves it. Additionally, a clinical-variable baseline generalizes more consistently (ROC-AUC $0.65-0.71$), indicating acquisition-specific variability in acoustics is a stronger driver of poor generalizability. High within-dataset performance is not enough. External validation is essential before cough-based TB models are clinically ready.
