---
title: "Human-AI Teaming Through the Lens of Calibration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.10906"
tags: ["人机协作", "校准", "委派机制"]
---

# Human-AI Teaming Through the Lens of Calibration

从统计校准视角分析人机组合与委派框架，指出组合不保持人类校准度，负担转移到拒答模型。

[阅读原文](https://arxiv.org/abs/2606.10906)

## 内容

arXiv:2606.10906v2 Announce Type: replace-cross
Abstract: We study models for human-AI teaming through the lens of statistical calibration. We assume the team consists of an AI model and human---both of which are calibrated with respect to some partitioning of the feature space---and expose how the calibration assumptions propagate into the teaming framework. In particular, we consider frameworks that either (i) combine human and model predictions or (ii) delegate prediction responsibility to either a human or model. We show via theoretical and empirical results that existing methods for combination do not preserve the human's degree of calibration. Methods for delegation (by the very act of delegation) preserve calibration of the downstream predictors but shift the burden onto the rejector meta-model that decides who predicts. The rejector must be calibrated finely enough to locate where each member is superior, a demand that grows with the human's expertise and becomes unattainable when the human relies on information the system cannot observe.
