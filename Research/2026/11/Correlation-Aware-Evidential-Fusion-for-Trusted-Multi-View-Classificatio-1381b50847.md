---
title: "Correlation-Aware Evidential Fusion for Trusted Multi-View Classification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33900"
tags: ["CAFE", "多视图分类", "证据融合"]
---

# Correlation-Aware Evidential Fusion for Trusted Multi-View Classification

提出相关感知证据融合框架CAFE，对视图私有证据做信任折扣，改善多视图分类与校准。

[阅读原文](https://arxiv.org/abs/2611.33900)

## 内容

arXiv:2611.33900v1 Announce Type: cross
Abstract: Trusted multi-view classification aims to make accurate and reliable predictions by integrating information from multiple views. Existing methods typically estimate class evidence and uncertainty for each view and combine the resulting opinions through aggregation rules. However, they generally treat different views as independent information sources, overlooking the correlations among them. Highly correlated views tend to produce similar evidence, and treating them as independent sources may repeatedly count consistent information and give it disproportionate influence, while weakening complementary evidence that provides additional information. Consequently, such correlation-unaware fusion may not only limit classification performance but also produce miscalibrated uncertainty estimates. To address this issue, we propose Correlation-Aware Fusion of Evidence (CAFE), a framework for trusted multi-view classification. CAFE applies complementarity-based trust discounting to the evidence produced by view-private experts and introduces a correlation-aware constraint to reduce the repeated contribution of similar evidence. It then learns sample-specific weights from the global multi-view context to adaptively combine the correlation-adjusted private evidence with cross-view collaborative evidence. Extensive experiments on six real-world datasets demonstrate that CAFE consistently improves classification and calibration performance in general settings, with particularly significant gains when strong correlations exist among views.
