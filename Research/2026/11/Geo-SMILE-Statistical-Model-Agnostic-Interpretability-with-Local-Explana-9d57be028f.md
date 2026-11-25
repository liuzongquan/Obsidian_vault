---
title: "Geo-SMILE: Statistical Model-Agnostic Interpretability with Local Explanations for Geospatial Machine Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31731"
tags: ["Geo-SMILE", "空间可解释性", "替代模型"]
---

# Geo-SMILE: Statistical Model-Agnostic Interpretability with Local Explanations for Geospatial Machine Learning

提出Geo-SMILE模型无关解释框架，用特征扰动与地理位移两条分支区分实质特征与位置响应，三个地理预测任务上留出替代保真度0.84-0.99。

[阅读原文](https://arxiv.org/abs/2611.31731)

## 内容

arXiv:2611.31731v1 Announce Type: cross
Abstract: Conventional post-hoc explanation methods were developed largely for non-spatial inputs and often provide limited explicit treatment of geographic context. We introduce Geo-SMILE, a model-agnostic framework that distinguishes substantive Feature explanation from geographic-position response through complementary perturbation branches. The Feature branch masks substantive predictors while retaining observed coordinates; the Geo branch relocates geographic units while holding substantive predictors fixed. Following the statistical-distance-weighted surrogate principle of SMILE, input-distribution Wasserstein distances determine coalition locality weights and weighted Ridge surrogates approximate expected black-box predictions. GeoSensitivity, signed in the keep orientation, quantifies fitted-model responses to geographic-player relocation under the specified design. Across crime prediction in Hull, housing-price prediction in Seattle and ride-hailing demand in Chicago, held-out weighted surrogate fidelity ranges from $R\_w^2=0.910$ to $0.989$ in the Feature branch and from $0.842$ to $0.906$ in the Geo branch. The framework makes geographic position an explicit object of post-hoc explanation while requiring separate assessment of interpretation, stability and reference dependence.
