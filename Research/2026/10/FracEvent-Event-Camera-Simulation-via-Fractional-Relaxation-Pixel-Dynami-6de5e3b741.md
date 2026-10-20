---
title: "FracEvent: Event-Camera Simulation via Fractional-Relaxation Pixel Dynamics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.26636"
tags: ["FracEvent", "事件相机", "分数阶弛豫"]
---

# FracEvent: Event-Camera Simulation via Fractional-Relaxation Pixel Dynamics

提出FracEvent，用分数阶弛豫电压动态模拟事件相机输出并保留响应状态，在事件流对比与图像重建、光流下游任务上取得领先结果。

[阅读原文](https://arxiv.org/abs/2606.26636)

## 内容

arXiv:2606.26636v3 Announce Type: replace
Abstract: Event cameras asynchronously report brightness changes with microsecond-level temporal resolution, but real event data remain difficult to collect at scale because specialized sensors, careful synchronization, and task-specific annotations are required. Event-camera simulation is therefore important to event-based vision tasks. Most practical simulators build on contrast-threshold event generation, some with additional filtering, stochastic noise, or calibrated sensor parameters. While effective, such formulations can simplify the temporal structure produced by a pixel's recent response history. We introduce FracEvent, a physics-inspired sensor-side simulator with compact fractional-relaxation voltage dynamics. Given a log-intensity trajectory, FracEvent combines fast and slow response modes, emits ON/OFF events by localizing threshold crossings on the continuous voltage trajectory, and updates the event reference while retaining the mode states. This retained state links residual response to later event timing. We evaluate FracEvent through direct event-stream comparison and downstream transfer on image reconstruction and optical flow estimation. Across multiple datasets, FracEvent achieves leading results on multiple metrics in both evaluations, showing its practical value for event-camera simulation. Project page: https://bonaparte233.github.io/FracEvent/
