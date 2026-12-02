---
title: "Revisiting Out-of-Distribution Molecular Property Prediction: Competitive Simple Models and the Importance of Evaluation Design"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00543"
tags: ["分子OOD", "Elastic Net", "评估设计"]
---

# Revisiting Out-of-Distribution Molecular Property Prediction: Competitive Simple Models and the Importance of Evaluation Design

复现并扩展BOOM基准，发现简单Elastic Net在分子OOD预测中具竞争力。

[阅读原文](https://arxiv.org/abs/2612.00543)

## 内容

arXiv:2612.00543v1 Announce Type: cross
Abstract: This study began as a reproduction of BOOM, a recent benchmark for out-of-distribution (OOD) molecular property prediction (Antoniuk et al., 2025), and developed into a broader investigation of how model choice, evaluation design, and metrics affect conclusions about molecular OOD performance. We reproduce and extend BOOM using six models spanning linear, tree-based, message-passing, pretrained language, and 3D-equivariant approaches. A simple Elastic Net model based on 2D molecular descriptors performs competitively with Chemprop on the original property-based OOD tasks, showing that increased model complexity does not necessarily translate into better extrapolation. This conclusion remains qualitatively robust across repeated runs and after validation-based hyperparameter tuning of Chemprop. In contrast, Random Forest and XGBoost perform poorly on these tasks, illustrating that the ability to extrapolate beyond the training target range, rather than model complexity alone, strongly influences performance. We further show that BOOM's original OOD evaluation measures extrapolation to extreme property values rather than structural novelty. Under our complementary structure-based OOD splits, all evaluated models obtain substantially higher $R^2$ scores and differences between models narrow. Finally, we identify a metric discrepancy in the original benchmark: values reported as $R^2$ correspond to squared Pearson correlation ($\rho^2$). Using the coefficient of determination instead reveals many strongly negative OOD scores and a more severe extrapolation problem. Together, these results show that simple models remain important baselines for molecular property prediction and that conclusions about OOD performance depend critically on the type of distribution shift, the models included, and the evaluation metric.
