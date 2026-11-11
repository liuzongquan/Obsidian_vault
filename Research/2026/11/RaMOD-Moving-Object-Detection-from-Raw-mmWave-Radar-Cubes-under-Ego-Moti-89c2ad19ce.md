---
title: "RaMOD: Moving-Object Detection from Raw mmWave Radar Cubes under Ego Motion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13271"
tags: ["RaMOD", "毫米波雷达", "动目标检测"]
---

# RaMOD: Moving-Object Detection from Raw mmWave Radar Cubes under Ego Motion

提出RaMOD，从原始毫米波RAD立方体检测动目标并估计速度，cube mAP达80.8%。

[阅读原文](https://arxiv.org/abs/2611.13271)

## 内容

arXiv:2611.13271v1 Announce Type: cross
Abstract: Millimeter-wave (mmWave) radar provides weather-robust sensing and direct Doppler measurements, yet automotive perception pipelines often reduce its output to sparse point clouds or two-dimensional projections, leaving raw range-azimuth-Doppler (RAD) cubes underutilized. Ego motion induces Doppler responses from world-static structures, while Doppler wrapping aliases radial velocities, complicating moving-object detection and velocity estimation. We present RaMOD (Radar-based Moving-Object Detection), a real-time framework for moving-object detection and velocity estimation from raw RAD cubes acquired by a vehicle-mounted single-chip radar. RaMOD explicitly estimates frame-wise ego motion and uses the estimated radar translational velocity to predict the Doppler region of world-static structures and suppress returns within it. It temporally encodes the suppressed cubes into multi-scale features to predict RAD-space boxes with class labels. For each detected object, it predicts radial and forward velocities under raw-Doppler and Doppler-unwrapped hypotheses, together with Doppler-wrapping probabilities. On our BRIDGE-Liv dataset, RaMOD outperforms all compared raw-radar methods across RAD-cube, RA, and RD detection settings, achieving 80.8% cube mAP at IoU 0.30, 15.7 percentage points above the strongest RAD-cube baseline. Velocity MAE is 1.128 m/s, with 99.87% Doppler-wrapping accuracy.
