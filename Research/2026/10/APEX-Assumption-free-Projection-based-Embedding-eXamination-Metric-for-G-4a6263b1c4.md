---
title: "APEX: Assumption-free Projection-based Embedding eXamination Metric for Generative Distribution Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.07786"
tags: ["APEX", "生成分布评估", "切片Wasserstein"]
---

# APEX: Assumption-free Projection-based Embedding eXamination Metric for Generative Distribution Evaluation

提出无假设生成分布评估指标APEX，用CLIP/DINOv2特征和切片Wasserstein距离，展示对视觉退化鲁棒及跨数据集稳定。

[阅读原文](https://arxiv.org/abs/2605.07786)

## 内容

arXiv:2605.07786v4 Announce Type: replace-cross
Abstract: As generative models achieve unprecedented visual quality, the gold standard for image evaluation remains traditional feature-distribution metrics. However, these metrics are provably hindered by the closed-vocabulary bottleneck of outdated features and the assumptive bias of rigid parametric formulations. Recent alternatives exploit modern backbones to solve the feature bottleneck, yet continue to suffer from parametric limitations. To close this gap, we introduce APEX (Assumption-free Projection-based Embedding eXamination), a novel evaluation framework leveraging two open-vocabulary foundation models (CLIP and DINOv2) as feature extractors and the Sliced Wasserstein Distance (SWD) as similarity measure. Since SWD requires no assumptions about the compared data distributions, APEX operates as an assumption-free metric. Moreover, we prove with theoretical and empirical evidences that it inherits effective scalability to high-dimensional spaces. Benchmarking APEX metrics against established baselines, we show that they exhibit strong robustness to visual degradations, intra- and cross-dataset stability, ensuring highly stable evaluations on out-of-domain datasets.
