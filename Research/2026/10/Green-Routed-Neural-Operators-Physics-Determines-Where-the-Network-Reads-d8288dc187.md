---
title: "Green-Routed Neural Operators: Physics Determines Where the Network Reads"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.05337"
tags: ["GRNO", "神经算子", "PDE预测"]
---

# Green-Routed Neural Operators: Physics Determines Where the Network Reads

提出Green-Routed神经算子GRNO，用控制方程决定潜在特征读取坐标，在五个PDE系统上取得最低相对L2误差。

[阅读原文](https://arxiv.org/abs/2610.05337)

## 内容

arXiv:2610.05337v2 Announce Type: replace-cross
Abstract: We identify a mismatch between the physical role of transport fields in many PDEs and their usual role in neural operators: PDEs use them to select read coordinates, whereas neural operators typically treat them only as input values. We address this mismatch with the Green-Routed Neural Operator (GRNO), which uses the governing equation to determine where latent features are sampled. A parameter-free equation adapter evaluates the diagnostic relation and constructs a departure map whose values are the read coordinates. A multiscale encoder-decoder combines centered and routed reads of latent features to learn the complete finite-time update. Across five two- and three-dimensional PDE systems, GRNO achieves the lowest mean final relative $L^2$ error on four under 40-step autoregressive evaluation and remains competitive on Keller-Segel. Fixed-weight route interventions reveal strong dependence on direction and spatial alignment in four systems, with weak dependence in Keller-Segel. In independently trained ablations, GRNO achieves lower mean errors than variants that supply the transport field only as an input feature, substitute a learned displacement for the equation-specified route, or apply the route with a spatial misalignment, across all five systems. It also substantially outperforms directly advecting the physical state and learning the remaining update, indicating that equation-specified read coordinates provide an effective structural prior for long-horizon PDE forecasting.
