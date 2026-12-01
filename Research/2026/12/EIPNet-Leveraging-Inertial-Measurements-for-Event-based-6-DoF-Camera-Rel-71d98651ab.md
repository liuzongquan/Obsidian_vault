---
title: "EIPNet: Leveraging Inertial Measurements for Event-based 6-DoF Camera Relocalization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38076"
tags: ["EIPNet", "事件相机", "惯性融合"]
---

# EIPNet: Leveraging Inertial Measurements for Event-based 6-DoF Camera Relocalization

利用事件平台自带IMU做6自由度重定位，中位位置与姿态误差分别降低58%和43%。

[阅读原文](https://arxiv.org/abs/2611.38076)

## 内容

arXiv:2611.38076v1 Announce Type: cross
Abstract: Event cameras are attractive sensors for 6-DoF camera relocalization thanks to their high temporal resolution, high dynamic range, and robustness to motion blur. Most event platforms, including the DAVIS240C used in standard benchmarks, embed a synchronized inertial measurement unit (IMU); yet, to date, every learning-based relocalization method discards it and regresses the pose from the event stream alone. In this letter, we revisit this design choice and quantify how much this freely available inertial modality can improve relocalization. We propose EIPNet, a lightweight event-inertial network that encodes events as a raw point cloud and fuses them with an inertial branch. On the DAVIS RPG benchmark, fusing the IMU reduces the median position and orientation errors by 58% and 43% respectively, allowing a 0.38M-parameter model to match or surpass the state-of-the-art PEPNet while using half of its parameters and running in real time on a CPU. An ablation study further reveals that a simple feature concatenation captures the entire gain, a more elaborate cross-attention fusion bringing no measurable improvement.
