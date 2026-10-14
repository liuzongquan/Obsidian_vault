---
title: "Geometry-Aware Reinforcement Learning for 2D Irregular Nesting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.10611"
tags: ["Polygons Transformer", "不规则排样", "强化学习"]
---

# Geometry-Aware Reinforcement Learning for 2D Irregular Nesting

PoT几何感知编码器结合组合优化强化学习求解二维不规则排样。

[阅读原文](https://arxiv.org/abs/2606.10611)

## 内容

arXiv:2606.10611v3 Announce Type: replace-cross
Abstract: Traditional heuristic solvers for the 2D irregular nesting problem share a fundamental limitation: they are blind to polygon geometry, relying on guided brute-force to navigate the continuous placement space with minimal geometrical guidance. In this paper, we argue that Reinforcement Learning is uniquely positioned to overcome this bottleneck. By pairing an optimization policy with a geometry-aware neural encoder, an agent can automatically discover rich geometric priors directly from data, utilizing these learned intuitions to strategically guide exploration. To realize this, we introduce the Polygons Transformer (PoT), a novel architecture that encodes 2D continuous vector geometries while allowing cross-polygon attention. We couple this novel architecture with a Combinatorial Optimization Reinforcement Learning (CORL) training framework to find optimal solutions. To support this paradigm, we release an open-source training dataset derived from complex geographic contours alongside a dedicated evaluation benchmark. Empirically, our agent slightly exceeds Sparrow, the state-of-the-art heuristic, on small (4-polygon) instances, while a clear scaling gap remains on larger (8-polygon) instances.
