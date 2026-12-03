---
title: "Implicit Drifting Policy: One-Step Action Generation via Conditional Expert Geometry"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.01098"
tags: ["IDP", "一步模仿学习", "生成策略"]
---

# Implicit Drifting Policy: One-Step Action Generation via Conditional Expert Geometry

提出隐式漂移策略，用条件专家几何实现一步动作生成，在2D、3D与真机操作上保持动作流形贴合。

[阅读原文](https://arxiv.org/abs/2606.01098)

## 内容

arXiv:2606.01098v2 Announce Type: replace-cross
Abstract: Generative action policies based on diffusion or flow matching excel in behavior cloning, yet their iterative sampling is prohibitive for high-frequency robot control. While recent one-step formulations alleviate this latency, they inevitably discard the intermediate trajectory evolution that provides crucial action correction. Directly recovering this mechanism by explicitly estimating a training-time drifting field is challenging under sparse conditional demonstrations. We introduce Implicit Drifting Policy (IDP), a one-step imitation learning framework that brings the training-time correction of Drifting into policy learning without explicit vector field estimation. IDP extracts a conditional expert geometry from the local variation of observation-similar expert actions, and compares it against a global reference geometry to isolate condition-specific constraints. This local geometric structure adaptively weights a scalar potential objective. Combined with an expert-proximal terminal evaluation, IDP incorporates local geometric correction into the one-step generator during training. Extensive evaluations across 2D, 3D, and real-world manipulation tasks show IDP effectively maintains adherence to valid action manifolds, improving upon explicit drifting methods and achieving competitive performance with strong one-step baselines.
