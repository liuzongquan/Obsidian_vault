---
title: "FedQCal: Quadratic Programming with Dual-Space Calibration for One-Shot Federated Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27170"
tags: ["单次联邦学习", "二次规划", "双空间校准"]
---

# FedQCal: Quadratic Programming with Dual-Space Calibration for One-Shot Federated Learning

提出FedQCal用最小范数二次规划聚合异构客户端模型，多数设置优于单轮FedAvg。

[阅读原文](https://arxiv.org/abs/2611.27170)

## 内容

arXiv:2611.27170v1 Announce Type: new
Abstract: One-shot federated learning must combine heterogeneous client models after a single upload. Different local class distributions make it difficult to decide which client updates to retain. We propose FedQCal, which uses a reference model trained on a small labeled server set to define alignment requirements for aggregation. The key idea is to retain sufficient reference alignment while avoiding unnecessarily large aggregation coefficients. A minimum-norm quadratic program (QP) enforces these requirements. Classification loss on the same server examples selects a merge through two dual variables, so the alignment thresholds need not be prescribed in advance. We prove that the selected coefficients remain exact QP solutions at their induced thresholds. A perturbation bound explains how coefficient norm limits the amplification of projection errors. Experiments on CIFAR-10, CIFAR-100, and SVHN show gains over one-round FedAvg in most settings. Ablations support reference-guided weighting and coefficient calibration, even with one labeled server image per class.
