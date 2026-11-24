---
title: "A ROS2 based Human-In-The-Loop Framework for UAV Search and Rescue Operations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29507"
tags: ["ROS2", "无人机搜救", "手势控制"]
---

# A ROS2 based Human-In-The-Loop Framework for UAV Search and Rescue Operations

提出基于ROS2的人在回路框架，用RGB-D与改进YOLOv11把操作员手势转为无人机导航指令，延迟低于50ms。

[阅读原文](https://arxiv.org/abs/2611.29507)

## 内容

arXiv:2611.29507v1 Announce Type: cross
Abstract: Existing Unmanned Aerial Vehicle (UAV) autonomy frameworks lack human contextual awareness, limiting real-time adaptability in unstructured Search and Rescue (SAR) environments. To address data availability, we propose a Robot Operating System (ROS2)-based human-in-the-loop (HITL) framework that translates human directional gestures (left/right) into UAV navigation commands using RGB-Depth (RGB-D) sensing and YOLOv11 (You Only Look Once). The deprecation of ROS1 necessitates migrating to ROS2, prioritising real-time communication, scalability, and long-term maintainability. Unlike approaches optimised for peak accuracy under ideal conditions, the proposed system prioritises robustness and real-time deployment in degraded SAR environments. Our system achieves 89% confidence in depth estimation under occlusion and varying environmental conditions in Gazebo-PX4 simulations. In foggy conditions, RGB-D fusion consistently provides more informative cues than RGB alone, with an average improvement of 46.7% across all scenarios and distances. The framework demonstrates superior occlusion handling (+15%), adaptive RGB-D fusion, temporal consistency modelling, and real-time deployment via a ROS2 data distribution service (DDS), with end-to-end latency below 50 ms. We evaluate the modified YOLOv11 and the depth-weighted pose estimation on a held-out simulated test set and on real people from the public UAV-GESTURE dataset, in clear air and in Koschmieder fog. Without retraining, the framework reads the gestures of real people with 80% accuracy, depth keeps 77% at a visibility of 10 m where RGB drops to 24%, and the modified YOLOv11 reaches 91% in simulation and 99% on held-out real people when trained on real data. The open-source ROS2 implementation eases the transition of SAR-UAV platforms from ROS1, enabling UAVs to act directly on operator gestures without complex path planning.
