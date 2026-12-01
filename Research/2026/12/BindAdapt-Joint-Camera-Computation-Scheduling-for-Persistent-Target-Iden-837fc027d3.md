---
title: "BindAdapt: Joint Camera-Computation Scheduling for Persistent Target Identity in PTZ Tracking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38995"
tags: ["BindAdapt", "PTZ跟踪", "身份保持"]
---

# BindAdapt: Joint Camera-Computation Scheduling for Persistent Target Identity in PTZ Tracking

提出BindAdapt联合调度相机运动与视觉算子，预测验证返回时间以保持目标身份，真实PTZ成功率达80.3%。

[阅读原文](https://arxiv.org/abs/2611.38995)

## 内容

arXiv:2611.38995v1 Announce Type: new
Abstract: Pan-tilt-zoom (PTZ) tracking can maintain a confident bounding box while following the wrong person. Recovering the designated identity depends on when verification results become available, because tracker memory continues to change while computation is pending. In controlled crossings, delaying the same identity check from before to after a crossing reduces two-second identity retention from 94.2% to 56.8%. We propose BindAdapt, which jointly schedules camera motion, visual operators, and operator start times to preserve target identity under computation and motion budgets. A provenance graph records the shared origins of observations and tracker-memory cues. An identity-response model, trained on paired rendered branches from the same tracker state, predicts result return times and subsequent identity-binding trajectories. A receding-horizon scheduler uses these predictions to select timed actions that minimize expected identity loss. Across 480 PTZ episodes rendered from panoramas, BindAdapt increases correct-target tracking time from 75.2% to 82.3% and reduces wrong binding from 7.3% to 4.4% over DAM4SAM with Chanakya-J at matched service time. Gains persist across three fixed tracking backbones and without artificial delay. On a real PTZ camera, identity success improves from 74.8% with Chanakya-J to 80.3%.
