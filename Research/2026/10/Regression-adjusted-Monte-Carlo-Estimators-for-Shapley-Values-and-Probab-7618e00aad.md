---
title: "Regression-adjusted Monte Carlo Estimators for Shapley Values and Probabilistic Values"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2506.11849"
tags: ["Shapley值估计", "回归蒙特卡洛", "XGBoost"]
---

# Regression-adjusted Monte Carlo Estimators for Shapley Values and Probabilistic Values

提出回归调整的蒙特卡洛估计器，结合任意函数族与交叉拟合，Shapley值误差最低降至原最优的1/3.4。

[阅读原文](https://arxiv.org/abs/2506.11849)

## 内容

arXiv:2506.11849v3 Announce Type: replace-cross
Abstract: With origins in game theory, probabilistic values like Shapley values, Banzhaf values, and semi-values have emerged as a central tool in explainable AI. They are used for feature attribution, data attribution, data valuation, and more. Since exact computation can require exponential time, research has focused on efficient approximation methods using two techniques: Monte Carlo sampling and linear regression formulations. In this work, we present a new way of combining both of these techniques. Our approach is more flexible than prior algorithms, allowing for linear regression to be replaced with any function family whose probabilistic values can be computed efficiently. This allows us to harness the accuracy of tree-based models like XGBoost; with cross-fitting, the method also produces unbiased estimates. From experiments across eight datasets, we find that our methods give state-of-the-art performance for estimating probabilistic values. For Shapley values, the error of our methods can be $11\times$ lower than Permutation SHAP (the most popular Monte Carlo method), $6.5\times$ lower than Kernel SHAP (the most popular linear regression method), and $3.4\times$ lower than Leverage SHAP (the prior state-of-the-art Shapley value estimator). For more general probabilistic values, we can obtain error $390\times$ lower than the best estimator from prior work.
