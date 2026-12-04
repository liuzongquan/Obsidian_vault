---
title: "Closed-Loop Velocity Matching for Physics-Guided Shape Optimization in Generative Latent Spaces"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04976"
tags: ["形状优化", "速度匹配", "潜空间"]
---

# Closed-Loop Velocity Matching for Physics-Guided Shape Optimization in Generative Latent Spaces

CLVM将潜空间物理形状优化表述为曲面运动控制，闭环速度匹配在同等物理增益下更好保持原形。

[阅读原文](https://arxiv.org/abs/2612.04976)

## 内容

arXiv:2612.04976v1 Announce Type: new
Abstract: Optimizing 3D shapes in the latent space of a pretrained generator can improve their physical performance, such as stiffness or drag. However, direct gradient descent on the physical objective concentrates changes in regions where the decoder responds strongly, often deforming the shape in unintended ways. Recent flow-based corrections keep the shape plausible, but each correction can undo part of the physical gain, and repeated corrections can turn the shape into a different design. Both problems arise because what the surface should do is left implicit. Classical level-set optimization makes it explicit as a normal velocity designed on the boundary. Adopting this perspective, we formulate physical shape optimization through a frozen 3D decoder as surface-motion control and introduce Closed-Loop Velocity Matching (CLVM). Each iteration has three stages. First, motion design specifies a target boundary velocity directly on the surface from physical sensitivities and constraints. Second, velocity matching finds the latent update that best reproduces this motion under a Sobolev metric. Finally, cumulative displacement feedback measures the gap between realized and intended surface changes and corrects subsequent requests. CLVM thus steers the motion of the surface. At matched physical gain, it preserves the input shape better than the tested baselines on both structural stiffness (Hunyuan3D-2.1) and aerodynamic drag (3DShape2VecSet). It also yields smoother geometry with less erosion of load and support surfaces.
