---
title: "ControlJEPA: Principled Trajectory Regularization via Lyapunov Tube Loss"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24951"
tags: ["ControlJEPA", "李雅普诺夫", "轨迹正则"]
---

# ControlJEPA: Principled Trajectory Regularization via Lyapunov Tube Loss

ControlJEPA用Lyapunov管损失约束隐状态轨迹，六个基准提升准确率。

[阅读原文](https://arxiv.org/abs/2610.24951)

## 内容

arXiv:2610.24951v1 Announce Type: cross
Abstract: Next-token prediction leaves hidden-state trajectories largely unconstrained, while existing geometric regularizers primarily control the direction rather than the magnitude of trajectory deviations. We introduce \emph{ControlJEPA}, a trajectory regularization framework based on a discrete-time Lyapunov contraction condition from practical Input-to-State Stability theory. Its Lyapunov Tube Loss penalizes violations of this condition on a normalized, scale-invariant measure of transversal deviation. When the contraction condition holds at every step, the hidden-state trajectory remains within an explicit tube around the reference secant. In the partial-ISS regime, we bound mean transversal energy, temporal variance, and average tube width using the Lyapunov loss and contraction parameters, with horizon-independent variance bounds under uniformly bounded violations. ControlJEPA requires no architectural modifications. Across six benchmarks and six model families, it consistently improves accuracy and data efficiency over standard fine-tuning and prior trajectory regularizers. The resulting smoother transversal profile also persists empirically during inference, when the regularizer is inactive. The code is publicly available at: \url{https://github.com/t-khanusa/ControlJEPA}
