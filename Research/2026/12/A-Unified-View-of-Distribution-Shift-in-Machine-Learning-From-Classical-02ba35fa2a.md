---
title: "A Unified View of Distribution Shift in Machine Learning: From Classical Foundations to Foundation Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40336"
tags: ["分布偏移", "综述", "基础模型"]
---

# A Unified View of Distribution Shift in Machine Learning: From Classical Foundations to Foundation Models

综述从经典机器学习到基础模型与世界模型的分布偏移术语、检测校正方法与基准。

[阅读原文](https://arxiv.org/abs/2611.40336)

## 内容

arXiv:2611.40336v1 Announce Type: cross
Abstract: Distribution shift occurs when the data distribution changes between training and deployment. This survey unifies the terminology used to study distribution shift across classical machine learning, federated learning, foundation models, and world models. We connect a taxonomy of changes in the joint distribution of inputs and labels to causal assumptions that determine which shifts can be identified. We review methods for shift detection, correction, and performance estimation without target labels, and organize adaptation methods by what target information is available and when. We synthesize evidence that changes in the label distribution conditional on inputs dominate on the tabular benchmarks reviewed, and connect the taxonomy to anomaly, open-set, and out-of-distribution detection. For foundation models, we examine effective robustness, robust fine-tuning, and test-time adaptation. For world models, where an agent's actions shape the data it encounters, we bound model-based decision error in terms of a policy-induced density ratio and a horizon-dependent model error, and identify conditions under which interaction reveals dynamics shifts on the visited support. We summarize benchmarks and metrics, compare the scope of 27 existing surveys, and outline open research problems.
