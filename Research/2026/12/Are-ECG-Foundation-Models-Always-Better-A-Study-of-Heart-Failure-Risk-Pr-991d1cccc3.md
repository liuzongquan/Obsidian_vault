---
title: "Are ECG Foundation Models Always Better? A Study of Heart Failure Risk Prediction and Fairness"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40104"
tags: ["ECG基础模型", "心衰预测", "公平性"]
---

# Are ECG Foundation Models Always Better? A Study of Heart Failure Risk Prediction and Fairness

首个按种族分层的ECG基础模型心衰风险预测公平性评估，监督ResNet1D以C指数0.800反而最优。

[阅读原文](https://arxiv.org/abs/2611.40104)

## 内容

arXiv:2611.40104v1 Announce Type: cross
Abstract: ECG foundation models which leverage self-supervised learning (SSL), can learn data-efficient, transferable representations from large-scale unlabelled ECG recordings to enable strong performance across a wide range of cardiac disease diagnostic tasks. However, few studies have explored the benefits of using foundation models for risk prediction tasks or whether they can improve demographic equity in these more challenging, yet clinically important, settings. To our knowledge, we present the first race-stratified fairness evaluation of a self-supervised ECG foundation model for incident heart failure (HF) risk prediction. We compare a supervised ResNet1D with an ECG foundation model (ECG-FM) using the Harvard-Emory ECG Database, with predictive performance measured by the concordance index (C-index) and fairness assessed across sex and racial subgroups using the Performance Gap (PG) and Coefficient of Variation (CV). Surprisingly, ResNet1D achieved the highest predictive performance, with a mean C-index of 0.800, significantly outperforming the pretrained ECG-FM (0.791) and the randomly initialised ECG-FM (0.789) (p<0.05). In contrast, the pretrained ECG-FM yielded the smallest racial disparities, while the randomly initialised ECG-FM exhibited the largest, indicating that pretraining could reduce performance disparities across demographic subgroups. Sex-related disparities were very mild across all models, likely because the dataset had a balanced sex distribution. Our study demonstrates that demographic fairness in clinical risk prediction cannot be characterised by aggregate predictive performance alone. As racial imbalance remains common in clinical datasets, algorithmic innovations should be accompanied by routine demographic subgroup evaluation to ensure the fairness, reliability, and trustworthiness of AI-ECG models before clinical deployment.
