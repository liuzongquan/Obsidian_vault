---
title: "Differential privacy representation geometry for medical image analysis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.01098"
tags: ["DP-RGMI", "差分隐私", "医学影像"]
---

# Differential privacy representation geometry for medical image analysis

提出DP-RGMI框架，将差分隐私影响分解为编码器几何与任务头利用，分析医学影像性能下降。

[阅读原文](https://arxiv.org/abs/2603.01098)

## 内容

arXiv:2603.01098v4 Announce Type: replace-cross
Abstract: Differential privacy (DP)'s effect in medical imaging is typically evaluated only through end-to-end performance, leaving the mechanism of privacy-induced utility loss unclear. We introduce Differential Privacy Representation Geometry for Medical Imaging (DP-RGMI), a framework that interprets DP as a structured transformation of representation space and decomposes performance degradation into encoder geometry and task-head utilization. Geometry is quantified by representation displacement from initialization and spectral effective dimension, while utilization is measured as the gap between linear-probe and end-to-end utility. Across over 594,000 images from four chest X-ray datasets and multiple pretrained initializations, we show that DP is consistently associated with a utilization gap even when linear separability is largely preserved. At the same time, displacement and spectral dimension exhibit non-monotonic, initialization- and dataset-dependent reshaping, indicating that DP alters representation anisotropy rather than uniformly collapsing features. Correlation analysis reveals that the association between end-to-end performance and utilization is robust across datasets but can vary by initialization, while geometric quantities capture additional prior- and dataset-conditioned variation. These findings position DP-RGMI as a reproducible framework for diagnosing privacy-induced failure modes and informing privacy model selection.
