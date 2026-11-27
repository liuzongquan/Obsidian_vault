---
title: "FairMed-XGB: A Bayesian-Optimised Multi-Metric Framework with Explainability for Demographic Equity in Critical Healthcare Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.14947"
tags: ["FairMed-XGB", "公平性", "MIMIC-IV"]
---

# FairMed-XGB: A Bayesian-Optimised Multi-Metric Framework with Explainability for Demographic Equity in Critical Healthcare Data

提出贝叶斯优化的多指标公平性框架FairMed-XGB，在MIMIC-IV-ED与eICU上显著降低性别差异且AUC下降小于0.02。

[阅读原文](https://arxiv.org/abs/2603.14947)

## 内容

arXiv:2603.14947v2 Announce Type: replace-cross
Abstract: Background:Machine learning models in emergency medicine often exhibit demographic biases, particularly gender disparities, which can compromise fairness, clinical trust, and decision-making reliability. Existing mitigation approaches typically optimise isolated fairness metrics, failing to address the multi-dimensional nature of bias while maintaining predictive performance and interpretability. Methods: We propose FairMed-XGB, a Bayesian-optimised, multi-metric fairness framework integrated into an XGBoost classifier. The model incorporates a composite fairness-aware loss function combining Statistical Parity Difference, Theil Index, and Wasserstein Distance. Bayesian optimisation is used to balance fairness and predictive accuracy. The framework is evaluated on seven cohorts derived from the MIMIC-IV-ED and eICU datasets. SHAP-based explainability is employed to analyse feature contributions and identify bias-related patterns. Results: FairMed-XGB significantly reduces gender-based disparities across all cohorts. Statistical Parity Difference decreases by 40-51% on MIMIC-IV-ED and 10-19% on eICU datasets. Theil Index values reduce by four to five orders of magnitude, approaching near-zero levels, while Wasserstein Distance decreases by 20-72%. These improvements are achieved with minimal impact on predictive performance (AUC-ROC reduction <0.02). SHAP analysis demonstrates reduced dependence on gender-proxy features and improved distributional fairness. Conclusions: FairMed-XGB provides a robust and interpretable framework for mitigating demographic bias in emergency medicine prediction models. By jointly optimising multiple fairness objectives and preserving model performance, it enables equitable and trustworthy AI deployment in high-stakes clinical settings. The integration of explainability further supports transparency and clinical adoption.
