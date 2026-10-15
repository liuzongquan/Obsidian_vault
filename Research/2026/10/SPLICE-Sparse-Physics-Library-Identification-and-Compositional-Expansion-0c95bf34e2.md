---
title: "SPLICE: Sparse Physics Library Identification and Compositional Expansion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17029"
tags: ["SPLICE", "神经算子", "物理机制发现"]
---

# SPLICE: Sparse Physics Library Identification and Compositional Expansion

提出SPLICE框架，在无机制标签的混合轨迹中发现神经算子并组合成零样本模拟器。

[阅读原文](https://arxiv.org/abs/2610.17029)

## 内容

arXiv:2610.17029v1 Announce Type: cross
Abstract: Neural operator splitting composes a library of neural operators, one per physical mechanism, into zero-shot simulators of new equations. Existing approaches, however, require these mechanisms and their labels to be specified in advance. We ask whether a pretrained library can instead be adapted and grown from unlabeled trajectories in which multiple mechanisms act simultaneously. We introduce SPLICE, a framework that discovers operators without mechanism labels on mixture data. The contributions of the candidate operators to each trajectory are inferred by solving a convex optimization problem. A calibrated test then assigns each discovered operator the mechanism it implements. Failure cases are also detectable, when the library lacks the required physics or when mechanisms are insufficiently separable. Across one and two dimensional systems, the discovered operators recover mechanisms from unlabeled mixtures and compose into zero-shot simulators of unseen equations; a frozen library can also grow an operator for physics absent from pretraining, without labels and without forgetting. On Navier-Stokes, the discovered operators compose about as accurately as their supervised counterparts.
