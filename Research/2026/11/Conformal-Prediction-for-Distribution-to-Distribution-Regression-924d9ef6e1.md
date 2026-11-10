---
title: "Conformal Prediction for Distribution-to-Distribution Regression"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06320"
tags: ["共形预测", "分布回归", "覆盖保证"]
---

# Conformal Prediction for Distribution-to-Distribution Regression

提出正交基空间中的共形预测框架，为分布到分布回归生成可解释且保覆盖的预测集。

[阅读原文](https://arxiv.org/abs/2611.06320)

## 内容

arXiv:2611.06320v2 Announce Type: replace-cross
Abstract: Conformal Prediction (CP) provides a model-agnostic framework for constructing finite-sample prediction sets with coverage guarantees and has become a tool for reliable decision-making in high-risk settings. Recent advances have extended Split Conformal Prediction to increasingly complex learning problems, including multilabel, high-dimensional, and functional outputs. In this work, we study CP for Distribution-to-Distribution Regression, a setting of growing interest across many application domains. We show that a naive application of Split CP yields prediction sets that, while marginally valid, are non-interpretable, e.g., lacking a well-defined volume or a tractable sampling procedure, and of limited practical value. To overcome this, we propose a new conformal framework that operates in an orthogonal basis space, producing interpretable prediction sets while preserving coverage guarantees. We further develop an adaptive variant with asymptotic conditional coverage under mild assumptions. Empirical results on synthetic and real-world datasets validate the effectiveness of the proposed approach. The code is publicly available at https://github.com/tuanhacs/conformal\_d2d.
