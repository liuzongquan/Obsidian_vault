---
title: "UAV-CinePilot: Can Embodied Foundation Models Master Autonomous Aerial Cinematography?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39384"
tags: ["UAV-CinePilot", "空中摄影", "基准测试"]
---

# UAV-CinePilot: Can Embodied Foundation Models Master Autonomous Aerial Cinematography?

构建语言引导无人机航拍闭环基准，9840条拍摄片段，九种策略在构图维持上普遍不足。

[阅读原文](https://arxiv.org/abs/2611.39384)

## 内容

arXiv:2611.39384v1 Announce Type: cross
Abstract: Language-guided aerial cinematography requires an unmanned aerial vehicle (UAV) to translate natural-language instructions into coordinated flight and camera motions while maintaining desired visual relationships with a subject. Unlike point-goal navigation or generic target tracking, autonomous filming demands simultaneous control over target-relative geometry, camera trajectory, and image framing. To systematically benchmark end-to-end embodied policies on this task, we introduce UAV-CinePilot, a closed-loop aerial cinematography benchmark. We define a structured photography task space with five factors: target state, relative distance, relative azimuth, relative elevation, and framing. Within this space, we instantiate four foundational shot families into 41 concrete cinematography semantics. Using Unreal Engine 5.5 and AirSim, we collect 9,840 language-annotated filming episodes across ten simulation environments and 149 subject instances. We further propose six complementary metrics to decouple motion correctness, task progress, subject retention, image framing, and extraneous motion. Closed-loop evaluations of nine representative policies across 2,460 test cases reveal a clear capability gap: while current embodied foundation models and action policies execute basic camera motions and keep subjects broadly in view, they struggle to sustain requested framing during motion, adapt to moving targets, and coordinate multiple simultaneous filming constraints.
