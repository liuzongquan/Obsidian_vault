---
title: "Compatibility-Conditioned Policy Preservation for Continual Vision-Language-Action Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38725"
tags: ["C2P2", "持续学习", "VLA策略"]
---

# Compatibility-Conditioned Policy Preservation for Continual Vision-Language-Action Learning

提出兼容性条件策略保持方法，错配观测与指令以分离保持目标与动作监督，仿真与真机操作均提升。

[阅读原文](https://arxiv.org/abs/2611.38725)

## 内容

arXiv:2611.38725v1 Announce Type: new
Abstract: Continual learning of vision-language-action (VLA) models aims to preserve previously learned behaviors while acquiring new manipulation tasks, requiring a careful balance between stability and plasticity. However, conventional preservation strategies from continual learning, including experience replay and knowledge distillation, face two challenges when applied to VLA policies. Experience replay provides limited supervision over historical observation-instruction conditions, leaving potentially useful conditions without explicit preservation constraints. Meanwhile, knowledge distillation may introduce conflicting supervision targets when applied under the task-aligned conditions, restricting new-task acquisition. To address these challenges, we propose a novel Compatibility-Conditioned Policy Preservation (C2P2) method. Cross-condition policy preservation pairs available observations with instructions from different tasks, using distinct instruction conditions to separate preservation targets from ground-truth action supervision. Furthermore, perceptual compatibility is estimated from instruction-derived object cues and vision-language similarities to adaptively select observations and weight preservation constraints. Experiments on simulation benchmarks and real-world robotic manipulation tasks demonstrate that our method improves policy preservation and overall continual learning performance. Project website: https://legenddddd.github.io/C2P2/.
