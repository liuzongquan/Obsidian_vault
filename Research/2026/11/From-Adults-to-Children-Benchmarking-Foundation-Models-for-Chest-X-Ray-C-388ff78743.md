---
title: "From Adults to Children: Benchmarking Foundation Models for Chest X-Ray Classification under Domain Shift"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.21809"
tags: ["胸片分类", "域偏移", "基础模型"]
---

# From Adults to Children: Benchmarking Foundation Models for Chest X-Ray Classification under Domain Shift

构建成人到儿童胸片分类域偏移基准，六个基础模型跨域后AUROC从约92%降至约78%。

[阅读原文](https://arxiv.org/abs/2610.21809)

## 内容

arXiv:2610.21809v2 Announce Type: replace
Abstract: Foundation models have shown significant potential across diverse fields and have been applied to medical imaging, but their robustness across patient populations remains unclear. In this work, we investigate foundation models' ability to generalize from adult to pediatric chest X-ray classification. To the best of our knowledge, this is the first benchmark to compare multiple foundation models under a common adult-to-pediatric evaluation setting while also analyzing the effect of adaptation depth. We harmonize VinDr-CXR and PediCXR into a five-label classification task and evaluate six foundation models and two CNN baselines. All models are adapted using adult data only and tested in both the in-domain and pediatric domains using linear probing, partial fine-tuning, and full fine-tuning. The benchmark reveals a clear and consistent trend: all models suffer a substantial performance degradation when transferred from adult to pediatric data, with drops exceeding 10 percentage points. While Macro-AUROC values reach approximately 92% on the adult test set, performance decreases to around 78% on the pediatric domain. Another important finding is that increasing the depth of adaptation improves pediatric performance on average, although the effect varies across models. Moreover, strong in-domain performance does not necessarily indicate greater robustness to domain shift.
