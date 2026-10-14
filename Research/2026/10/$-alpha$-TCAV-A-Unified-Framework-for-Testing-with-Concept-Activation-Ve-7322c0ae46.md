---
title: "$\\alpha$-TCAV: A Unified Framework for Testing with Concept Activation Vectors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.15688"
tags: ["α-TCAV", "概念激活向量", "可解释性"]
---

# $\alpha$-TCAV: A Unified Framework for Testing with Concept Activation Vectors

提出α-TCAV参数化统一框架，用平滑函数替代不连续指示函数，分析TCAV分数分布并给出原则性参数选择，挑战多CAV采样预算拆分实践。

[阅读原文](https://arxiv.org/abs/2605.15688)

## 内容

arXiv:2605.15688v2 Announce Type: replace-cross
Abstract: Concept Activation Vectors (CAV) and the Testing with CAVs (TCAV) method are fundamental tools for concept-based explainability in deep learning, yet their practical utility is limited by the variability across different samples of concept and non-concept examples. We analyze this stochastic nature of CAVs, and identify a fundamental flaw in the standard TCAV score, its instability by using a discontinuous indicator function. To address this, we introduce $\alpha$-TCAV, a parameterized unified framework that replaces the discontinuous indicator with a smooth function, which recovers TCAV as a limiting case. Under realistic assumptions, we characterize the score distributions and derive principled parameter choices: one matches the mean of its averaged counterpart, Multi-TCAV, with no larger variance using a single CAV; the other provides a calibrated probability that the concept positively influences the model output. Our analysis and experiments provide practical guidance and challenge the established practice of splitting the sampling budget across multiple CAVs.
