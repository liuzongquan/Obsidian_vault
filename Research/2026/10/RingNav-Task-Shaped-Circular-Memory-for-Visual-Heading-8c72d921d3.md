---
title: "RingNav: Task-Shaped Circular Memory for Visual Heading"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19044"
tags: ["RingNav", "视觉航向", "环形记忆"]
---

# RingNav: Task-Shaped Circular Memory for Visual Heading

提出仅10.6k参数的视觉航向估计器RingNav，将记忆约束在圆周流形上，TartanAir上转角误差降27%，树莓派Zero 2W跑27.3Hz。

[阅读原文](https://arxiv.org/abs/2610.19044)

## 内容

arXiv:2610.19044v1 Announce Type: cross
Abstract: Tiny robots have limited computation and memory, yet visual navigation systems often maintain more state than a task requires. We ask whether persistent memory can instead be shaped by the task. We present \textbf{RingNav}, a \(10.6\)k--parameter visual heading estimator that constrains its memory to the circular manifold \(S^1\). RingNav learns only the turn between consecutive images, while heading is composed directly on the circle. On the TartanAir Visual SLAM Challenge, RingNav reduces mean absolute turn error by \(27\%\) and accumulated heading error over $4$ sec by \(15\%\) relative to a similarly sized learned-memory model. The structured update also gives exactly zero turn for identical frames and exact cancellation under sequence reversal. Without fine-tuning, RingNav transfers to real-world drone experiments and continues estimating heading under severe visual degradation. RingNav runs at $27.3$Hz on Raspberry Pi Zero 2W and can be deployed on an ultra-low power GAP8 processor at $33.4$Hz.
