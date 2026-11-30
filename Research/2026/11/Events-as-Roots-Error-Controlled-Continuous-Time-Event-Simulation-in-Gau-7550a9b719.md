---
title: "Events as Roots: Error-Controlled Continuous-Time Event Simulation in Gaussian Driving Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37103"
tags: ["EvRoot", "事件相机模拟", "误差控制"]
---

# Events as Roots: Error-Controlled Continuous-Time Event Simulation in Gaussian Driving Scenes

提出EvRoot连续时间事件模拟器，在3D高斯驾驶场景中以误差控制求解亮度阈值事件。

[阅读原文](https://arxiv.org/abs/2611.37103)

## 内容

arXiv:2611.37103v1 Announce Type: new
Abstract: Compared with frame cameras, event cameras offer higher temporal resolution and a wider dynamic range for autonomous driving, yet acquiring and annotating real event data remains costly. Existing simulators typically estimate event times from discrete brightness samples, tying timing accuracy to sampling density while incurring substantial rendering costs and errors at occlusion boundaries. We present EvRoot, a continuous-time event simulator for driving scenes represented by 3D Gaussians that formulates event generation as root finding for the brightness-threshold equation under explicit error control. An analytic tangent renderer computes log brightness and its temporal derivative in a single pass. An embedded Hermite controller adaptively refines time intervals until coarse and refined interpolants agree on the number, polarity, and timing of threshold crossings within a prescribed time tolerance. Visibility-aware bracketing localizes events at occlusion boundaries, while sparse tile scheduling restricts rendering to regions requiring refinement. On synthetic driving benchmarks, EvRoot achieves timing accuracy comparable to 64 kHz frame-driven simulation using approximately 1/100 of the rendering cost and running 5x faster. Evaluations on real recordings demonstrate improved event fidelity, while optical-flow networks trained on our simulated events perform comparably to those trained on real events. Code is available at https://github.com/siyingli99/EvRoot.
