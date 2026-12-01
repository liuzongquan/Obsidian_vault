---
title: "Filtering Framework for Aircraft Localization During Taxiing Using Semantic Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40163"
tags: ["机场定位", "语义分割", "贝叶斯滤波"]
---

# Filtering Framework for Aircraft Localization During Taxiing Using Semantic Segmentation

结合语义分割与贝叶斯滤波实现机场滑行概率定位，横/纵向中位误差0.07m与1.95m。

[阅读原文](https://arxiv.org/abs/2611.40163)

## 内容

arXiv:2611.40163v1 Announce Type: cross
Abstract: Autonomous airport taxiing requires accurate localization on complex airport surfaces. Backup systems that do not depend on satellite navigation are needed to reduce failure risk and improve operational resilience. Vision-based systems have emerged as a promising alternative, but existing vision-based approaches do not yet provide probabilistic absolute position estimates with calibrated uncertainty. We present an end-to-end pipeline that combines an image segmentation network with a Bayesian filtering approach to produce a probabilistic position estimate. Instead of directly using the image segmentations in the filter, we first compute the principal components to compress the high-dimensional segmentation masks into compact representations. We calibrate the probabilistic position estimate via a post-hoc multivariate Student-t distribution transfer. To support training and evaluation, we release the first publicly available dataset for vision-based airport surface localization, consisting of 10,000 static image-mask pairs and 120 trajectories at Ohio University Airport. We evaluate our framework on a suite of simulated trajectories based on tracking accuracy and calibration of the reported probabilistic estimate. Across 60 test trajectories, the filter achieves a median cross-track error of 0.07 m, a median along-track error of 1.95 m, and an expected calibration error of 0.045 after post-hoc distributional recalibration.
