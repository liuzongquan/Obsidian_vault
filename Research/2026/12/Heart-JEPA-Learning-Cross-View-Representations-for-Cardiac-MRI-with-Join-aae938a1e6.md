---
title: "Heart-JEPA:Learning Cross-View Representations for Cardiac MRI with Joint-Embedding Predictive Architectures"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40012"
tags: ["Heart-JEPA", "心脏MRI", "跨视角预训练"]
---

# Heart-JEPA:Learning Cross-View Representations for Cardiac MRI with Joint-Embedding Predictive Architectures

提出Heart-JEPA，用跨视图掩码潜变量预测预训练心脏MRI表示，跨视图R²达0.48。

[阅读原文](https://arxiv.org/abs/2611.40012)

## 内容

arXiv:2611.40012v1 Announce Type: new
Abstract: Cine cardiac magnetic resonance imaging (CMR) captures the same heart from complementary anatomical views. We ask whether a predictor trained on one view can be reused on another. We introduce HEART-JEPA, a joint-embedding predictive architecture that learns from paired views by predicting masked latent features across anatomical planes without spatially matched patches. We pretrained HEART-JEPA on 39,992 UK Biobank participants. On 15,935 participants excluded from pretraining, structural phenotype prediction achieved a cross-view $R^2$ of 0.48 when both the source standardizer and predictor were held fixed. In matched experiments, cross-view pretraining improved direct transfer over same-view pretraining. A target-specific probe reached $R^2 = 0.536$ on the same-view features. Target-moment normalization and paired Procrustes alignment both left direct transfer below zero for that model. In the expanded cohort, HEART-JEPA also outperformed cross-view contrastive learning on cardiac phenotype probing and on structural and functional transfer. In a separate seven-model benchmark, linear probes on concatenated frozen features from all three views achieved the lowest mean absolute error for left ventricular ejection fraction (3.19 percentage points), with competitive results for right ventricular ejection fraction.
