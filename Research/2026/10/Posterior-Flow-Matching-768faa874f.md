---
title: "Posterior Flow Matching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13994"
tags: ["流匹配", "不确定性", "生成模型"]
---

# Posterior Flow Matching

提出后验流匹配PFM，同时学习条件速度均值与逐分量方差，支持均值驱动ODE与后验驱动SDE，在图像、点云、分子与动作生成上提升质量。

[阅读原文](https://arxiv.org/abs/2610.13994)

## 内容

arXiv:2610.13994v1 Announce Type: cross
Abstract: Flow matching learns how to transport noise toward data, but its mean prediction does not directly report the endpoint uncertainty remaining at an intermediate state. This paper introduces Posterior Flow Matching (PFM), a general generative modeling framework that learns conditional velocity means and componentwise variances with a Gaussian posterior model. The same model evaluation supplies both a transport prediction and endpoint uncertainty, making posterior diagnostics available throughout generation. These learned moments support a mean-driven ordinary differential equation (ODE) and a posterior-driven stochastic differential equation (SDE), whose local noise scales adapt to the predicted uncertainty. Across image, point-cloud, molecular, and action generation, PFM improves generation quality and provides endpoint-posterior readouts throughout generation.
