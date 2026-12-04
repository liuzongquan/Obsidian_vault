---
title: "Multi-Object Vector Sketch Animation via Occlusion Resolution and Motion Planning Choreography"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05301"
tags: ["OmniScribble", "矢量草图", "遮挡重建"]
---

# Multi-Object Vector Sketch Animation via Occlusion Resolution and Motion Planning Choreography

提出全自动多对象矢量草图动画框架OmniScribble，处理遮挡恢复与运动规划编排。

[阅读原文](https://arxiv.org/abs/2612.05301)

## 内容

arXiv:2612.05301v1 Announce Type: new
Abstract: Automatically animating multi-object vector sketches requires simultaneously understanding scene structure, resolving occlusions, and synthesizing coordinated object motions. Building on SDS-based sketch animation and recent automatic multi-object motion planning, we present OmniScribble, a fully automatic framework that focuses on two difficulties these methods leave open: recovering occluded geometry and stabilizing continuous vector motion. Given a multi-object vector sketch, vision-language models identify participating objects, localize them via grid-based spatial reasoning, and generate object-specific motion descriptions. An occlusion-aware reconstruction restores incomplete objects before a diffusion-guided vector optimization synthesizes temporally smooth animations using hybrid Bernstein-Fourier trajectory modeling and motion regularization. We also introduce a benchmark of 60 new multi-object vector sketches, which we evaluate together with 60 sketches from an existing benchmark. Experiments and a user study show that OmniScribble produces animations that are preferred over prior methods.
