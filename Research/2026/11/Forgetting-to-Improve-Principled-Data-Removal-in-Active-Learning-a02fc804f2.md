---
title: "Forgetting to Improve: Principled Data Removal in Active Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04054"
tags: ["主动学习", "数据移除", "影响函数"]
---

# Forgetting to Improve: Principled Data Removal in Active Learning

提出Forgetting to Improve方法，基于影响函数移除有害数据样本。

[阅读原文](https://arxiv.org/abs/2611.04054)

## 内容

arXiv:2611.04054v1 Announce Type: new
Abstract: The uncertainty of a statistical model is most commonly factorized into an aleatoric and an epistemic part. This factorization changes how predictions are interpreted in downstream decision tasks. Importantly, except for the idealistic scenario with no model mismatch, the quantification is a characteristic of the model and not the data generating process. In this paper, we propose Forgetting to Improve a method that reduces this discrepancy by incorporating the task into the modeling framework. Our key insight is to acknowledge that in scenarios of model mismatch, data can have a detrimental effect on the modeling for a specific task. Based on this insight, we propose an influence function for Gaussian process models that allows for principled removal of detrimental data samples. We showcase the flexibility of this approach by demonstrating significant improvements across a range of tasks, including Bayesian optimization, model-based reinforcement learning, and transductive learning.
