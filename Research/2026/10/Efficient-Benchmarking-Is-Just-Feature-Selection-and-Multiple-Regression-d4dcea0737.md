---
title: "Efficient Benchmarking Is Just Feature Selection and Multiple Regression"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.25773"
tags: ["mRMR", "基准预测", "核岭回归"]
---

# Efficient Benchmarking Is Just Feature Selection and Multiple Regression

将高效基准评测重述为特征选择加多元回归，用核岭回归与mRMR选题目显著降低预测误差。

[阅读原文](https://arxiv.org/abs/2605.25773)

## 内容

arXiv:2605.25773v3 Announce Type: replace-cross
Abstract: Efficient benchmarking techniques aim to lower the computational cost of evaluating LLMs by predicting full benchmark scores using only a subset of a benchmark's questions. By reframing this problem as an instance of multiple regression with feature selection, we find that existing efficient benchmarking methods can be greatly improved by simply using kernel ridge regression at the prediction stage. Additionally, using an information-theoretic feature-selection algorithm called minimum redundancy maximum relevance (mRMR), we can further improve upon these methods by selecting question subsets that will be maximally useful for prediction. Except in very data-poor settings, these approaches consistently achieve smaller prediction errors (in both MAE and RMSE), and greater ranking correlation between predicted and true scores (in both Spearman $\rho$ and Kendall $\tau$) across a range of benchmarks using both binary and continuous metrics. Furthermore, mRMR subsampling is much faster than competitor methods (which often involve fitting probabilistic models or running clustering algorithms), and is more likely to select the same questions under different random seeds or training data splits. Tutorial code can be found at https://github.com/sambowyer/mrmr\_eval .
