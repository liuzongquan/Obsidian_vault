---
title: "Beyond Geometric Closure: Measuring and Diagnosing Mechanical Consistency in Visual Dynamics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24619"
tags: ["机械一致性", "视觉动力学", "SI审计"]
---

# Beyond Geometric Closure: Measuring and Diagnosing Mechanical Consistency in Visual Dynamics

提出视觉动力学机械一致性度量框架，用SI审计拆分几何可行性与力能平衡，并在平面装配与视频预测模型上评测。

[阅读原文](https://arxiv.org/abs/2610.24619)

## 内容

arXiv:2610.24619v1 Announce Type: new
Abstract: Visual accuracy leaves open whether predicted motion obeys dynamics. We introduce a framework for measuring and diagnosing mechanical consistency in visual dynamics. An independent SI audit of rigid closed chains separates geometric admissibility, reaction-free actuator effort, and work--energy balance. Continuous scoring measures progress against fixed engineering targets, while reference replay quantifies measurement error. With three seeds per setting, we evaluate KeyCLD and CON across 343 planar assemblies at 64/256 pixels and V-JEPA + AC and LingBot-VA on 100 shared spatial test assemblies. CON reduces image MSE by 37.6%/37.2% relative to persistence, yet neither planar model attains valid native geometry. At 256 pixels, calibrated RGB replay places forecast errors far above measurement error. With exact states, KeyCLD preserves geometry and RK4 training raises its score from 52.65 to 64.30. In both spatial pathways, CAD/IK reconstruction restores geometry while mean actuator residuals exceed five times the engineering targets. The interventions distinguish gains in visual prediction and geometric admissibility from remaining force and energy errors.
