---
title: "An integrated interpretable control effectiveness learning and nonlinear control allocation methodology for overactuated aircraft"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.13794"
tags: ["控制分配", "SINDy", "过驱动飞机"]
---

# An integrated interpretable control effectiveness learning and nonlinear control allocation methodology for overactuated aircraft

用SINDy从飞行数据学习可解释控制效能模型，并设计在线自适应非线性控制分配方法。

[阅读原文](https://arxiv.org/abs/2606.13794)

## 内容

arXiv:2606.13794v3 Announce Type: replace-cross
Abstract: Nonlinear dynamics and the strong couplings that arise between multiple effectors undermine the assumptions behind conventional, linear control allocation techniques. When flight enters regimes where nonlinear effects dominate, linear allocators exhibit reduced accuracy due to increased model mismatch, which subsequently degrades performance and robustness of the flight control system. High fidelity onboard models and black box data driven approaches can recover accuracy across the flight envelope, but respectively impose computational burdens prohibitive for real time allocation and sacrifice the interpretability required for verification and fault diagnosis. This paper addresses these limitations by learning an explicit, physics constrained analytical model of the control effectiveness mapping from representative flight data using Sparse Identification of Nonlinear Dynamics. The resulting mapping is compact, interpretable, and admits analytical derivatives, enabling efficient computation within nonlinear solvers that additionally incorporate actuator dynamics, without requiring an onboard model. An online adaptation mechanism monitors prediction residuals and refreshes the model when significant plant changes are detected, providing graceful reconfiguration under actuator failures and varying operating conditions. The methodology is evaluated on a high fidelity nonlinear benchmark aircraft across a range of aggressive maneuvers, achieving accuracy comparable to a full nonlinear onboard model while substantially reducing computational cost relative to established baselines.
