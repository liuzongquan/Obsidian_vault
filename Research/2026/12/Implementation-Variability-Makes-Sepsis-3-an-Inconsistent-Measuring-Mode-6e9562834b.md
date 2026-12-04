---
title: "Implementation Variability Makes Sepsis-3 an Inconsistent Measuring Model for Early AI Prediction on Clinical Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05538"
tags: ["Sepsis-3", "实现差异", "临床AI"]
---

# Implementation Variability Makes Sepsis-3 an Inconsistent Measuring Model for Early AI Prediction on Clinical Data

研究显示Sepsis-3实现差异使模型较专家标签AUROC低至18点，对齐实现后差距缩至3点。

[阅读原文](https://arxiv.org/abs/2612.05538)

## 内容

arXiv:2612.05538v1 Announce Type: new
Abstract: Electronic health records (EHRs) have enabled AI-assisted early disease prediction. Most approaches apply consensus definitions to future clinical values and train models to predict the resulting labels from earlier observations. Using Sepsis-3 as example, we show that measurement variability limits consensus-based approaches. We distinguish variability in fundamental clinical measurements from implementation variability in derived measurement functions, including suspected infection (SI), organ dysfunction (OD), and sepsis onset. A variance component analysis of an inter-definition comparison identifies SI as primary contributor, followed by sepsis onset and OD. Similar patterns emerge when comparing Sepsis-3 implementations with site-specific expert labels. This disagreement propagates to machine learning: models trained on Sepsis-3 labels significantly underperform expert-trained models by up to 18 AUROC and 13 F1 points against ground-truth labels. Measurement variability has two consequences: Published AI results are difficult to compare because seemingly identical Sepsis-3 labels differ across studies. Discrepancies between Sepsis-3 and expert labels reduce predictive performance on site-specific ground-truth. We show that aligning implementations with expert labels reduces the gap to 3 AUROC points and 2 F1 points, however, there is no unique best definition for diagnostic and prognostic tasks. Thus, transparent reporting of implementations is essential for reproducibility and comparability in AI research.
