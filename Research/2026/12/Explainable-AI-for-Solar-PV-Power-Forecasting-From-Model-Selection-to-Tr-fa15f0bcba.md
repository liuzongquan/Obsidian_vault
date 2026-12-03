---
title: "Explainable AI for Solar PV Power Forecasting: From Model Selection to Trustworthy, Reproducible Deployment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25894"
tags: ["光伏功率预测", "可解释AI", "SHAP"]
---

# Explainable AI for Solar PV Power Forecasting: From Model Selection to Trustworthy, Reproducible Deployment

给出可复现的光伏功率预测工作流并结合可解释性，测试年nRMSE为装机容量11.6%。

[阅读原文](https://arxiv.org/abs/2611.25894)

## 内容

arXiv:2611.25894v2 Announce Type: replace
Abstract: Machine learning (ML) is now a standard tool for forecasting the output of solar photovoltaic (PV) plants, yet published accuracy figures are often hard to compare and harder to trust. Many studies validate with random splits, report no reference forecast, and present feature attributions without saying what they can and cannot show. This paper reviews the main families of ML methods for PV power forecasting and resource assessment, from tree ensembles to deep and foundation models, and sets out a reproducible workflow that combines automated model search with explainable AI. The workflow is then tested on an openly available dataset: a 16.32 kWp plant in Porto, Portugal, forecast one day ahead from a 4 km numerical weather prediction grid. Over a full test year, the best models reach a normalised root mean square error (nRMSE) of 11.6% of installed capacity, about half the error of smart persistence. The choice of input features changed accuracy far more than the choice among strong algorithms, and shuffled cross-validation was mildly optimistic. After conformal calibration, the nominal 80% prediction intervals covered 81.7% of observations, against 64.5% before. SHAP rankings stayed stable when the model was retrained on different periods but shifted when correlated inputs were removed, so attributions should be read as properties of a model rather than of the plant. The paper closes with practical lessons and open problems, including deployment on edge hardware and the effect of a changing climate.
