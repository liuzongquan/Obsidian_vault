---
title: "LIBERO-RIG: A Hardware-Setup Robustness Benchmark for Vision-Language-Action Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18843"
tags: ["LIBERO-RIG", "VLA鲁棒性", "硬件扰动"]
---

# LIBERO-RIG: A Hardware-Setup Robustness Benchmark for Vision-Language-Action Models

发布LIBERO-RIG基准，评估VLA模型在机器人硬件与设置扰动下的鲁棒性。

[阅读原文](https://arxiv.org/abs/2610.18843)

## 内容

arXiv:2610.18843v1 Announce Type: cross
Abstract: Robot policies are expected to generalize across deployment environments, including variations in the robot itself: cameras are bumped and remounted, calibrations drift, controllers run at different rates, and end-effector pads wear down. We present LIBERO-RIG, a benchmark that perturbs only the robot's hardware and setup while holding every LIBERO task fixed. The benchmark spans eleven perturbation axes, including camera mounting and optics, camera-to-arm calibration, actuation gain, control rate, proprioceptive noise, base pose, table height, and gripper pads. Each axis has five severity levels, yielding 210 conditions across the four LIBERO suites. We evaluate nine recent vision-language-action models using 500 episodes per condition and substantiate each finding with rigorous statistical tests. Pooled success falls from 0.932 to 0.767 at the middle severity and 0.509 at the highest severity. Performance degradation varies substantially across perturbation axes and action interfaces, and training on visual perturbations does not mitigate faults that leave camera images unchanged. We release the benchmark together with manifests specifying the fixed perturbation parameters for each episode.
