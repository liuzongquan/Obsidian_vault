---
title: "AETHER: An Autonomous-driving Evaluation Testbed with High-fidelity Environment Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37062"
tags: ["AETHER", "闭环评测", "高斯环境"]
---

# AETHER: An Autonomous-driving Evaluation Testbed with High-fidelity Environment Reconstruction

提出AETHER闭环评测平台，将真实驾驶日志转为交互高斯环境，用于相机-LiDAR端到端规划器评测。

[阅读原文](https://arxiv.org/abs/2611.37062)

## 内容

arXiv:2611.37062v1 Announce Type: new
Abstract: Closed-loop evaluation of end-to-end driving requires sensor observations that remain faithful once the policy departs from the recorded trajectory, and road users that respond to the ego rather than replay the log. We present AETHER, a testbed that turns real driving logs into interactive Gaussian environments for camera-LiDAR closed-loop evaluation of off-the-shelf end-to-end planners. AETHER renders both sensors from shared Gaussian geometry, restores novel views with a learned restorer, and flags each step by whether perception fidelity is preserved at the current deviation from the log. Vehicles move on a route-anchored ground with consistent attitude, while pedestrians and riders are driven by an online model that couples crossing intent, root motion, full-body pose, and ground contact. Across nuScenes and PandaSet with four representative planners, AETHER sustains high-fidelity camera and LiDAR observations under policy-induced viewpoint shifts, outperforming existing view restoration and matching dedicated LiDAR reconstruction at a fraction of its training cost, while its pedestrians and riders are behaviorally realistic and physically consistent. Our closed-loop study further reveals that replaying logged traffic inflates collision rates while under-counting collisions caused by the ego itself. Code is available at https://github.com/siyingli99/Aether.
