---
title: "Provably Accurate Shapley Value Estimation via Leverage Score Sampling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2410.01917"
tags: ["LeverageSHAP", "杠杆分采样", "Shapley值"]
---

# Provably Accurate Shapley Value Estimation via Leverage Score Sampling

提出Leverage SHAP，以O(n log n)次模型评估给出可证Shapley值估计，误差较Kernel SHAP降低约50%。

[阅读原文](https://arxiv.org/abs/2410.01917)

## 内容

arXiv:2410.01917v3 Announce Type: replace-cross
Abstract: Originally introduced in game theory, Shapley values have emerged as a central tool in explainable machine learning, where they are used to attribute model predictions to specific input features. However, computing Shapley values exactly is expensive: for a general model with $n$ features, $O(2^n)$ model evaluations are necessary. To address this issue, approximation algorithms are widely used. One of the most popular is the Kernel SHAP algorithm, which is model agnostic and remarkably effective in practice. At the time of our original submission, no strong non-asymptotic complexity guarantees were known for Kernel SHAP. We address this issue by introducing Leverage SHAP, a lightweight modification of Kernel SHAP that provides provably accurate Shapley value estimates with just $O(n\log n)$ model evaluations. Our approach takes advantage of a connection between Shapley value estimation and agnostic active learning by employing leverage score sampling, a powerful regression tool. Beyond theoretical guarantees, we find that Leverage SHAP achieves an approximately $50\%$ reduction in error compared to the highly optimized implementation of Kernel SHAP in the widely used SHAP library [Lundberg & Lee, 2017].
