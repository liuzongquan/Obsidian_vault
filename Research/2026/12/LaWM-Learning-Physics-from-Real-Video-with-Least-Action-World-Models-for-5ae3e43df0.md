---
title: "LaWM: Learning Physics from Real Video with Least Action World Models for Long-Horizon Consistency"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.08279"
tags: ["LaWM", "最小作用量", "世界模型"]
---

# LaWM: Learning Physics from Real Video with Least Action World Models for Long-Horizon Consistency

LaWM以最小作用量原理从真实视频学习世界模型，在12类运动和42帧长程预测中优于黑盒基线。

[阅读原文](https://arxiv.org/abs/2605.08279)

## 内容

arXiv:2605.08279v2 Announce Type: replace-cross
Abstract: Learning world models that predict how the physical world evolves from visual observations is central to embodied AI and to robotic planning. Visual world models advance learned features with unconstrained transition networks, so physical laws do not govern the transition. Physics-grounded approaches either take physics as given through simulators, losses, or guidance, or learn it with structured networks trained on states or simulated renderings of one physical system at a time. We present Least Action World Models (LaWM), a unified visual world model whose transition rule is the Principle of Least Action over learnable physical properties. (i) LaWM operates directly on real video, where a frozen visual foundation model reads object-centric generalized coordinates and a learned variational integrator advances them without ground-truth states or simulators. (ii) The Lagrangian and the nonconservative forces are inferred from the observed context through the discrete Lagrange-d'Alembert principle, so that a single model covers conservative, damped, and driven motion. (iii) External forces enter the update as an explicit channel, which extends LaWM to action-conditioned prediction. On real videos of twelve motion types, LaWM outperforms complete perception and prediction systems built on black-box, continuous-time, Lagrangian, and variational-integrator transitions in prediction accuracy and in the rate of diverging rollouts, and retains this advantage over 42-frame rollouts. Given the same coordinates, LaWM matches the accuracy of black-box transitions while its Lagrangian and forces remain explicit, and adding learned forces to a conservative variational integrator most improves the prediction of dissipative motion.
