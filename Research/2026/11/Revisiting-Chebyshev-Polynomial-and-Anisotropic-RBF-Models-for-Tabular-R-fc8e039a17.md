---
title: "Revisiting Chebyshev Polynomial and Anisotropic RBF Models for Tabular Regression"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.22422"
tags: ["切比雪夫回归", "表格回归", "RBF网络"]
---

# Revisiting Chebyshev Polynomial and Anisotropic RBF Models for Tabular Regression

在55个表格回归数据集上比较平滑基模型与树集成，中等数据规模下精度相当且预测更稳定。

[阅读原文](https://arxiv.org/abs/2602.22422)

## 内容

arXiv:2602.22422v3 Announce Type: replace-cross
Abstract: Smooth-basis models such as Chebyshev polynomial regressors and radial basis function (RBF) networks are well established in numerical analysis. Their continuously differentiable prediction surfaces suit surrogate optimisation, sensitivity analysis, and other settings where the response varies gradually with inputs. Despite these properties, smooth models seldom appear in tabular regression, where tree ensembles dominate. We ask whether they can compete, benchmarking models across 55 regression datasets organised by application domain.
We develop an anisotropic RBF network with data-driven centre placement and gradient-based width optimisation, a ridge-regularised Chebyshev polynomial regressor, and a smooth-tree hybrid (Chebyshev model tree), with all three released as scikit-learn-compatible packages. We benchmark these against tree ensembles, a bin-based additive model, a pre-trained transformer and standard baselines, evaluating accuracy alongside the train-test gap and prediction stability under retraining.
The transformer ranks first on accuracy across most datasets, but its GPU dependence, prediction cost, and dataset-size limits constrain deployment in the CPU-based settings common across applied science and industry. Among CPU-viable models, smooth models and tree ensembles are statistically tied on accuracy at the medium data scale that characterises most of our datasets (up to roughly 50,000 samples and 50 features). In a full-scale check on eight datasets, XGBoost achieved the highest mean accuracy, with the Chebyshev model tree close behind. At matched accuracy, smooth-basis models tend to exhibit tighter train-test gaps, an empirical proxy for prediction stability under retraining. We recommend including smooth-basis models among the candidate models for tabular regression, particularly when downstream use benefits from smooth prediction surfaces.
