---
title: "LEON: Operator-Structured Latent Evolution for World Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.27259"
tags: ["LEON", "世界模型", "潜在算子"]
---

# LEON: Operator-Structured Latent Evolution for World Modeling

从受控力学演化推导潜空间共享算子族，LEON在单臂与双臂操作上提升平均策略成功率。

[阅读原文](https://arxiv.org/abs/2608.27259)

## 内容

arXiv:2608.27259v2 Announce Type: replace-cross
Abstract: Modeling action-conditioned physical evolution is fundamental to latent world models. World Action Models (WAMs) couple such models with policy learning through predictive supervision or future-conditioned action generation. Yet their latent transitions typically rely on transformer-based predictors, leaving dynamical structure to be learned implicitly from data. We derive a latent-transition formulation from controlled mechanical evolution. A common finite-dimensional projection of observable dynamics yields a shared operator family affine in physical control and an explicit projection residual. Guided by this principle, we introduce the Latent Evolution Operator Network (LEON), which adapts pretrained visual features into learned observables and evolves them through an affine family of shared operator matrices and complementary additive updates. Coefficients inferred from evolving observables and action-related context modulate the operators. We instantiate LEON in two WAM architectures while preserving their distinct original prediction targets and policy interfaces. Across single-arm and bimanual manipulation, LEON improves average policy success over corresponding WAM baselines, including under diverse perturbations. Ablations support its observable adaptation and operator-structured evolution, while controlled-system evaluations demonstrate improved extrapolation beyond training conditions.
