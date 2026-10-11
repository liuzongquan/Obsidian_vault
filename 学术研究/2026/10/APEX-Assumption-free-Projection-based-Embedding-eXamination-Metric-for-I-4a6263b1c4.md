---
title: "APEX: Assumption-free Projection-based Embedding eXamination Metric for Image Quality Assessment"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 79
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.07786"
tags: ["APEX", "图像质量评估", "SW距离"]
---

# APEX: Assumption-free Projection-based Embedding eXamination Metric for Image Quality Assessment

提出APEX图像质量评估框架，使用切片Wasserstein距离与CLIP/DINOv2特征。

[阅读原文](https://arxiv.org/abs/2605.07786)

## 内容

arXiv:2605.07786v3 Announce Type: replace-cross
Abstract: As generative models achieve unprecedented visual quality, the gold standard for image evaluation remains traditional feature-distribution metrics (e.g., FID). However, these metrics are provably hindered by the closed-vocabulary bottleneck of outdated features and the assumptive bias of rigid parametric formulations. Recent alternatives exploit modern backbones to solve the feature bottleneck, yet continue to suffer from parametric limitations. To close this gap, we introduce APEX (Assumption-free Projection-based Embedding eXamination), a novel evaluation framework leveraging the Sliced Wasserstein Distance as a mathematically grounded, assumption-free similarity measure. APEX inherits effective scalability to high-dimensional spaces, as we prove with theoretical and empirical evidences. Moreover, APEX is embedding-agnostic and uses two open-vocabulary foundation models, CLIP and DINOv2, as feature extractors. Benchmarking APEX against established baselines reveals superior robustness to visual degradations. Additionally, we show that APEX metrics exhibit intra- and cross-dataset stability, ensuring highly stable evaluations on out-of-domain datasets.
