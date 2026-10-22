---
title: "Distilling Multi-Teacher Scoring Principles for Unsupervised Time Series Anomaly Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29063"
tags: ["AnoMix", "异常检测", "多教师蒸馏"]
---

# Distilling Multi-Teacher Scoring Principles for Unsupervised Time Series Anomaly Detection

提出AnoMix将多个异构无监督异常检测器的打分原则蒸馏进8万参数以下的小模型，零样本变体可迁移到未见数据集。

[阅读原文](https://arxiv.org/abs/2610.29063)

## 内容

arXiv:2610.29063v1 Announce Type: cross
Abstract: Time series anomalies take diverse forms, and individual detectors encode different anomaly scoring principles that rarely cover all anomaly types. Recent unsupervised time-series anomaly detectors provide complementary scoring signals, yet deploying them as an ensemble preserves the inference and maintenance cost of every individual detector. We study whether heterogeneous teacher detectors can be distilled into a single lightweight detector in the unsupervised setting, where no anomaly labels are available to define a shared target. AnoMix addresses this by extracting weak pairwise supervision from the training-set anomaly scores of frozen teachers. It normalizes each teacher score sequence independently and trains the student with CoRank, a multi-teacher ranking-distillation objective that converts teacher score gaps into pairwise supervision through teacher consensus. Across seven benchmark datasets, AnoMix successfully integrates complementary teacher scoring principles into a single deployable model, improving over individual detectors and static score ensembles while using a compact student with under 80k parameters on the benchmark settings. A zero-shot variant further shows that the distilled ranking signal transfers to unseen datasets and can outperform large pretrained time-series foundation models for anomaly detection.
