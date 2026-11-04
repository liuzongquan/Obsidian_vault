---
title: "When Model Complexity Matters in Cross-Subject Naturalistic fMRI Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04041"
tags: ["fMRI", "编码模型", "BOLD预测"]
---

# When Model Complexity Matters in Cross-Subject Naturalistic fMRI Prediction

在三个fMRI数据集上比较线性与非线性预测器，发现预训练视觉特征有益，历史BOLD收益随递归预测延长而减弱。

[阅读原文](https://arxiv.org/abs/2611.04041)

## 内容

arXiv:2611.04041v1 Announce Type: cross
Abstract: Increasingly complex neural models predict blood-oxygen-level-dependent (BOLD) responses to naturalistic stimuli, but the predictive value of this added complexity remains unclear. We ask when pretrained stimulus representations help and how much downstream complexity is needed, with and without recent measured BOLD history. We compare linear diagnostic references and nonlinear predictors across HCP movie fMRI (154 subjects), BOLD Moments (10 subjects), and Algonauts 2025 (4 subjects). Under a shared offline protocol, models are fitted on training subjects and evaluated on held-out subjects viewing largely familiar stimuli, without refitting. Pretrained visual features generally improve prediction over raw pixels; for linear autoregression, this advantage becomes more pronounced over longer rollouts (recursive predictions without additional measured BOLD). Measured BOLD history provides substantial gains that generally diminish {as rollouts lengthen}. Nonlinear stimulus-only predictors can improve on linear readouts, whereas linear autoregression provides a strong history-conditioned baseline. Controls examine context length, regularization, fitting procedures, and model capacity. Regional response consistency across subjects is associated with held-out prediction accuracy, while less consistent regions tend to gain more from measured history. In paired simulations with fixed linear neural dynamics, slower hemodynamic responses generally sustain high temporal prediction correlations over longer rollouts, illustrating how the observation process can contribute to predictive persistence. Together, these findings support evaluating stimulus representations and downstream complexity separately, using history-conditioned linear prediction as a diagnostic reference under matched inputs and measurement availability.
