---
title: "ActiveAlign: Aligning Egocentric Manipulation via Active Perception"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36859"
tags: ["ActiveAlign", "主动感知", "Real2Sim"]
---

# ActiveAlign: Aligning Egocentric Manipulation via Active Perception

提出ActiveAlign利用主动挥手与触觉反馈对齐Real2Sim2Real，在Unitree G1上实现按钮、滑块等毫米级精细操作。

[阅读原文](https://arxiv.org/abs/2610.36859)

## 内容

arXiv:2610.36859v1 Announce Type: cross
Abstract: Real-to-Sim-to-Real (Real2Sim2Real) enables structured world representations for planning, interpretability, and safe execution. Most existing approaches rely on passive perception, which creates real2sim gaps due to imperfect observation. Inspired by how humans perceive actively through actions, we propose ActiveAlign, a framework that leverages active perception to align the Real2Sim2Real gap from interactions. ActiveAlign introduces two complementary modules: (i) ActiveAlign-Waving, which performs hand-eye calibration by exploiting active hand motions and differentiable rendering, and (ii) ActiveAlign-Touching, which refines object alignment through tactile feedback to achieve millimeter-level precision. Together, these capabilities enable strong real2sim alignment. We demonstrate that ActiveAlign-Waving can be used to curate simulation environments for open-sourced uncalibrated robot manipulation datasets, and demonstrate on a real Unitree G1 robot that ActiveAlign enables fine manipulation of millimeter-scale objects such as pressing buttons and moving sliders.
