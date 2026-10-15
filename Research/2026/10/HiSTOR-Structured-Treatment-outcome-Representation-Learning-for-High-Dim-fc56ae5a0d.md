---
title: "HiSTOR: Structured Treatment-outcome Representation Learning for High-Dimensional Longitudinal Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17739"
tags: ["HiSTOR", "纵向数据", "反事实预测"]
---

# HiSTOR: Structured Treatment-outcome Representation Learning for High-Dimensional Longitudinal Data

提出HiSTOR端到端框架，结合非线性降维与纵向反事实预测，支持多步治疗序列下的结果估计。

[阅读原文](https://arxiv.org/abs/2610.17739)

## 内容

arXiv:2610.17739v1 Announce Type: cross
Abstract: Estimating potential outcomes under alternative treatment sequences is essential for personalized decision-making, but remains challenging with high-dimensional covariates and time-varying confounding. In this study, we propose HiSTOR (High-dimensional Structured Treatment-Outcome Representation), an end-to-end framework that integrates nonlinear dimension reduction with longitudinal counterfactual prediction. The central idea is to learn structured low-dimensional representations of both current patient states and evolving histories, according to their shared and distinct relationships with treatment assignment and outcomes. This extends latent-space covariate adjustment to longitudinal settings, jointly addressing covariate dimensionality and historical complexity. The resulting framework supports one-step and multi-step outcome prediction under specified treatment sequences. Experiments on CVSim and CancerSim demonstrate the superiority of HiSTOR across varying covariate dimensions, confounding strengths, and prediction horizons compared to state-of-the-art methods. To sum up, HiSTOR offers a unified approach to connecting high-dimensional covariate adjustment with longitudinal potential-outcome prediction.
