---
title: "Uncertainty Quantification in Pairwise Difference Learning for Classification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21554"
tags: ["成对差分学习", "不确定性", "分类"]
---

# Uncertainty Quantification in Pairwise Difference Learning for Classification

论文提出分类的成对差分学习PDL及元学习技术，并扩展aleatoric与epistemic不确定性度量。

[阅读原文](https://arxiv.org/abs/2610.21554)

## 内容

arXiv:2610.21554v1 Announce Type: cross
Abstract: Instead of learning a mapping from instances to outcomes in the standard way, the key idea of pairwise difference learning (PDL) is to learn a function that takes two instances as input and predicts the difference between the respective outcomes. Given a function of this kind, predictions for a query instance are derived from every training example and then averaged. We propose a version of PDL for the task of classification and propose a suitable meta-learning technique for this purpose. Moreover, we address the problem of uncertainty quantification, i.e., of representing and quantifying the uncertainty of a PDL classifier's predictions in a faithful manner. Building on recent work on the decomposition of total uncertainty into aleatoric and epistemic components, we propose different ways of extending corresponding measures to the setting of PDL, depending on how and to what extent uncertainty is represented by the underlying base learner. In large-scale empirical studies, we analyze both the predictive accuracy and the uncertainty awareness of our PDL classifier.
