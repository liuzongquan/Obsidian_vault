---
title: "Robust Taylor-Lagrange Control for Safety-Critical Systems with Guaranteed Feasibility"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.20076"
tags: ["安全控制", "TLC", "可行性保持"]
---

# Robust Taylor-Lagrange Control for Safety-Critical Systems with Guaranteed Feasibility

提出鲁棒TLC控制，在离散化下保持安全约束可行性并减少超参数。

[阅读原文](https://arxiv.org/abs/2602.20076)

## 内容

arXiv:2602.20076v2 Announce Type: replace-cross
Abstract: The Control Barrier Function (CBF) method has been widely adopted in solving safety-critical control problems. However, the existence of a CBF is only a sufficient condition for system safety. The recently proposed Taylor-Lagrange Control (TLC) method addresses this limitation by providing a necessary and sufficient condition, but it is still vulnerable to the feasibility preservation problem (e.g., due to the inter-sampling effect when time is discretized). In this paper, we propose a robust TLC (rTLC) method to address the feasibility preservation problem and show how to use it to solve optimal control problems. Specifically, the rTLC method expands the safety function to an order higher than its relative degree using Taylor's expansion with Lagrange remainder, which allows the control to explicitly show up at the current time instead of a future time in the original TLC method. This implies that the safety constraint remains satisfied over the entire discretization time interval that follows. Moreover, the rTLC method naturally addresses the feasibility preservation problem with only a single hyper-parameter (the discretization time interval size during implementation), compared to significantly more parameters for its counterparts. Finally, we illustrate the effectiveness of the proposed rTLC method through an adaptive cruise control problem, and compare it with existing safety-critical control methods.
