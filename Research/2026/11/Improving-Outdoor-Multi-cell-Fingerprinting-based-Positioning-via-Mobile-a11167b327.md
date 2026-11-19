---
title: "Improving Outdoor Multi-cell Fingerprinting-based Positioning via Mobile Data Augmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.19405"
tags: ["指纹定位", "数据增强", "MDT"]
---

# Improving Outdoor Multi-cell Fingerprinting-based Positioning via Mobile Data Augmentation

提出KDE-1NN免训练移动数据增强框架，提升多小区指纹定位精度，稀疏高速场景中位误差最多降30%。

[阅读原文](https://arxiv.org/abs/2509.19405)

## 内容

arXiv:2509.19405v3 Announce Type: replace-cross
Abstract: Accurate outdoor positioning in cellular networks is hindered by sparse, heterogeneous measurement collections and the high cost of exhaustive site surveys. This paper introduces a lightweight, modular mobile data augmentation framework designed to enhance multi-cell fingerprinting-based positioning using operator-collected minimization of drive test (MDT) records. The proposed approach decouples spatial and radio-feature synthesis: kernel density estimation (KDE) models the empirical spatial distribution to generate geographically coherent synthetic locations, while a 1-nearest-neighbor (1NN)-based block produces augmented per-cell radio fingerprints. The architecture is intentionally training-free, interpretable, and suitable for distributed or on-premise operator deployments, supporting privacy-aware workflows. We both validate each augmentation module independently and assess its end-to-end impact on fingerprinting-based positioning using a real-world MDT dataset provided by an Italian mobile network operator across diverse urban and peri-urban scenarios. Results show that the proposed KDE-1NN augmentation consistently improves positioning performance with respect to state-of-the-art approaches, reducing the median positioning error by up to 30% (specifically achieved at an augmentation rate of x30 in the highly sparse highway scenario). We also observe region-dependent saturation effects, which emerge most rapidly in scenarios with high user density where the information gain from additional synthetic samples quickly diminishes. Overall, the framework offers a practical, low-complexity path to enhance operator positioning services using existing mobile data traces.
