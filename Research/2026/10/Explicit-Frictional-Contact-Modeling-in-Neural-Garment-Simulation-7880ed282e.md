---
title: "Explicit Frictional Contact Modeling in Neural Garment Simulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33492"
tags: ["服装仿真", "摩擦系数", "GNN"]
---

# Explicit Frictional Contact Modeling in Neural Garment Simulation

提出模块化接触算子接在冻结GNN预测器后显式施加库仑摩擦，μ响应单调，运行时间约为求解器八分之一。

[阅读原文](https://arxiv.org/abs/2610.33492)

## 内容

arXiv:2610.33492v1 Announce Type: new
Abstract: Graph neural networks (GNNs) simulate garments efficiently through physics-based self-supervision, but leave body-garment friction implicit or inside training energies, with no friction coefficient $\mu$ to set at inference; retraining the tested GNNs with a coefficient-specific friction term barely responds to $\mu$. Optimization-based solvers decide each contact's stick-slip state from the reaction that governs it, but only by re-optimizing the garment state at every step; a friction term in a one-pass training objective acts as a fixed-weight penalty on sliding, and the trained weights apply no per-contact Coulomb condition at inference. We therefore resolve friction explicitly after prediction: a Modular Contact Operator, attached to a frozen predictor without retraining or an iterative solve, estimates the normal load, applies a closed-form Coulomb correction along a path across body triangles, and propagates the induced motion through the cloth as a linearized membrane wave. On HOOD and ContourCraft, it raises sticking and lowers slip monotonically in $\mu$, tracking a reference solver's response while coefficient-specific retraining stays flat, with low penetration and reference-consistent stretching at an eighth of the solver's runtime.
