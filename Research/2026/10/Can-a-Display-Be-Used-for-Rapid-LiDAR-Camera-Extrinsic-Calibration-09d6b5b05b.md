---
title: "Can a Display Be Used for Rapid LiDAR-Camera Extrinsic Calibration?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28571"
tags: ["ScreenCalib", "激光雷达标定", "相机标定"]
---

# Can a Display Be Used for Rapid LiDAR-Camera Extrinsic Calibration?

ScreenCalib用普通显示屏完成LiDAR-相机外参标定，支持单姿态与多姿态联合优化。

[阅读原文](https://arxiv.org/abs/2610.28571)

## 内容

arXiv:2610.28571v1 Announce Type: new
Abstract: ScreenCalib enables light detection and ranging (LiDAR)--camera extrinsic calibration using an ordinary programmable display, providing known visual markers and controlled geometry while reducing dedicated target preparation. The camera observes displayed AprilTags, whereas the LiDAR measures the physical screen surface and boundary, requiring indirect cross-modal association. Display geometry introduces association ambiguities, while indoor clutter complicates extraction. ScreenCalib addresses these challenges through tag-guided display extraction, geometric hypothesis generation and refinement, and surrounding scene edges for ambiguity resolution. The single-pose mode requires only one static placement. The joint multi-pose mode combines independent static observations through cross-pose consensus and jointly refines the shared extrinsics and tag scale, reducing sensitivity to tag-size measurement errors without requiring continuous motion or inter-pose trajectory estimation. Experiments in simulation and on three different sensor platforms cover mechanical and nonrepetitive LiDARs in clean and cluttered environments. Benchmark results show that ScreenCalib outperforms competitive calibration-board-based methods in translation accuracy. Joint multi-pose refinement further reduces mean rotation and translation errors across the three platforms and improves rendered-map alignment. Evaluation across readily available displays, including cell phones, tablets, laptops, computer monitors, and televisions, further examines ScreenCalib's versatility as a practical alternative to dedicated calibration targets. The source code is available at https://github.com/ZuhaoZou2026/ScreenCalib.
