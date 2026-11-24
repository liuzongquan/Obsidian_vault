---
title: "Predicting Inference-Time Scaling Gains from Labeled Validation-Set Output Statistics"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.02981"
tags: ["Best-of-N", "验证集统计", "预测器"]
---

# Predicting Inference-Time Scaling Gains from Labeled Validation-Set Output Statistics

用标注验证集上采样输出的四个统计特征拟合岭回归预测best-of-N增益，与实测增益的Spearman相关达0.90，可提前筛选候选配置。

[阅读原文](https://arxiv.org/abs/2606.02981)

## 内容

arXiv:2606.02981v2 Announce Type: replace
Abstract: Verifier-selected best-of-N scaling (drawing N candidate answers from a language model and returning the one a reward model ranks highest) improves accuracy by an amount that varies across models, but measuring that gain directly requires both candidate generation and reward-model scoring. Prior work links cheap statistics of a model's sampled outputs and validation-set correctness (how often samples agree, how diverse they are, how confident the model is, and where correct samples appear) to model behavior, but does not isolate which of these form a compact predictor of best-of-N gain. We fit ridge predictors on features from one round of sampling on a labeled validation set, use bootstrap-Lasso to measure how often candidate features are selected across resamples, and give an error bound that accounts for the limits of a linear predictor. Using only four features, our predictor achieves a Spearman rank correlation of 0.90 with measured best-of-N gains. The evaluation spans math and code configurations from three base-model families and six post-training methods. The intended use is labeled validation-set screening of candidate configurations after the shared generation pass and before paying the full reward-model scoring cost.
