---
title: "OperatorSHAP: Fast and Accurate Shapley Value Estimation for Neural Operators"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.28065"
tags: ["OperatorSHAP", "Shapley值", "神经算子"]
---

# OperatorSHAP: Fast and Accurate Shapley Value Estimation for Neural Operators

提出网格无关的OperatorSHAP，为神经算子训练FastSHAP类解释器，实现跨分辨率可迁移归因。

[阅读原文](https://arxiv.org/abs/2606.28065)

## 内容

arXiv:2606.28065v2 Announce Type: replace-cross
Abstract: Understanding model predictions is essential for physical applications, where outputs often inform safety-critical decisions, such as structural load assessment, weather warnings, and clinical diagnosis. Shapley values satisfy many desirable properties as an attribution method, but their computational cost during inference hinders their practical use. Current amortized explainers, such as FastSHAP, are limited to homogeneous inputs, which is problematic for physical applications where data often comes from irregular grids and geometries. We introduce OperatorSHAP, a grid-agnostic attribution method that allows us to train FastSHAP-like explainers for neural operators. We establish a theoretical framework for attributions in function space, connecting to Aumann-Shapley values. We further show that OperatorSHAP's explanations are consistent with state-of-the-art discrete Shapley values across resolutions and transfer across grid sizes without retraining.
