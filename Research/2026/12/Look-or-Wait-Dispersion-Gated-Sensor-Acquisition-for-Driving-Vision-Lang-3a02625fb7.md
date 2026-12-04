---
title: "Look or Wait: Dispersion-Gated Sensor Acquisition for Driving Vision-Language-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04672"
tags: ["驾驶VLA", "离散度门控", "传感器获取"]
---

# Look or Wait: Dispersion-Gated Sensor Acquisition for Driving Vision-Language-Action Models

用驾驶VLA自身采样离散度预测规划误差并决定何时调用更多传感器，30%帧开相机即获43%收益。

[阅读原文](https://arxiv.org/abs/2612.04672)

## 内容

arXiv:2612.04672v1 Announce Type: new
Abstract: Driving vision-language-action (VLA) models commit to a trajectory from whatever sensors they are given, with no native signal that the stream is not enough. We ask whether that signal is already in the model: can its own sampling disagreement (dispersion, measured before acting) tell it when its sensors are insufficient, when to look or to wait, and which sensor to acquire? On a 10B driving VLA restricted to its forward camera, split-half dispersion predicts the committed plan's error across 768 held-out scenes (rho = +0.33) and, more usefully, where restoring the cameras pays: the camera gain grows from +0.58 to +1.49 m across dispersion quartiles. A calibrated threshold transfers to unseen clips, turning cameras on for 30% of frames while capturing 43% of the benefit; the same statistic drives deferral, closing 43% of the oracle risk-coverage gap; and a camera dose-response localizes the need to seeing further rather than wider: one added tele camera closes 86% of the late-horizon gap, two side cameras 34%. The loop replicates with LiDAR on a truncated-diffusion planner (NAVSIM), where dispersion beats the planner's own mode-based uncertainty, and two audits confirm the signal is information, not an order-statistics artifact. One statistic, read before acting, prices when to look, when to wait, and which sensor to turn on.
