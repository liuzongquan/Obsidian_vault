---
title: "Accuracy of Noise Ceiling Estimators for Brain Scores"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32792"
tags: ["noise ceiling", "脑信号评分", "fMRI"]
---

# Accuracy of Noise Ceiling Estimators for Brain Scores

建立统一数学框架推导四种噪声上限估计器的闭式表达，发现现有方法在多种设定下低估真实噪声上限，并给出实践建议。

[阅读原文](https://arxiv.org/abs/2611.32792)

## 内容

arXiv:2611.32792v1 Announce Type: new
Abstract: The internal activations of modern machine learning models align surprisingly well with the activities recorded in real brains. In the last five years, the alignment between encoding models and brain activities, often called brain scores, has steadily increased. Because brain recordings are noisy, there exists an upper bound to the brain scores that any model can achieve. This bound, called the noise ceiling, is crucial for two reasons: it determines whether further improvements in model performance are possible, and it enables meaningful comparisons of brain scores across benchmarks. The field has developed multiple approaches to estimate noise ceilings, but the statistical properties of existing estimators remain poorly understood, leaving it unclear in which experimental settings they provide reliable estimates. Here, we introduce a unified mathematical framework for brain recordings, use it to derive closed-form expressions for four commonly used noise ceiling estimators, and provide theoretical predictions for the behavior of each estimator. We validate the theoretical predictions with simulations that we compare to noise ceiling estimates in existing fMRI and EEG datasets. We find that the existing methods underestimate the true noise ceiling in different settings. We conclude with recommendations for best practice in different situations.
