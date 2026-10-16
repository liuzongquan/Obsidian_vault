---
title: "SHRED: Self-Play for Heterogeneous Road-Users without Expert Demonstrations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20866"
tags: ["SHRED", "异质自博弈", "交通仿真"]
---

# SHRED: Self-Play for Heterogeneous Road-Users without Expert Demonstrations

提出SHRED无专家示范异质自博弈框架，联合训练车辆行人骑行者并提升交通真实性。

[阅读原文](https://arxiv.org/abs/2610.20866)

## 内容

arXiv:2610.20866v1 Announce Type: cross
Abstract: Realistic traffic simulation and autonomous planning both depend on modeling interactions among heterogeneous road users whose dynamics, constraints, and behaviors differ fundamentally. Existing approaches predominantly learn realistic interaction behavior from large-scale human driving demonstrations. In this work, we ask whether such behavior can instead emerge purely through self-play. We present SHRED, a framework that jointly trains vehicles, pedestrians, and cyclists through large-scale heterogeneous self-play from random initialization, without demonstrations or logged-trajectory replay. SHRED combines type-specific dynamics and objectives with procedural scenario generation and per-agent randomization, allowing diverse behaviors to emerge through closed-loop interaction. On the Waymo Open Sim Agents Challenge (WOSAC), SHRED jointly controls all three road-user types and outperforms both the closest demonstration-free self-play baseline and prior self-play methods that use demonstration-trained reference policies. Policies trained only on nuPlan map geometry retain comparable realism under zero-shot evaluation on Waymo. For planning, SHRED outperforms all compared planners on the interaction-heavy InterPlan benchmark. Controlled ablations show that heterogeneity in self-play improves both traffic realism and planning performance, with particularly large planning gains in interaction-heavy scenarios. Together, these results establish heterogeneous procedural self-play as a scalable, demonstration-free paradigm for learning realistic and interactive traffic behavior.
