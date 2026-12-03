---
title: "EgoCo: From Egocentric Perception to Object-Centric Collaborative Carrying"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04361"
tags: ["EgoCo", "协作搬运", "人形机器人"]
---

# EgoCo: From Egocentric Perception to Object-Centric Collaborative Carrying

提出EgoCo分层框架，仅用机载LiDAR、本体感受和机器人通信实现双人形机器人协作搬运，并在两台Unitree G1上部署验证。

[阅读原文](https://arxiv.org/abs/2612.04361)

## 内容

arXiv:2612.04361v1 Announce Type: cross
Abstract: Two humanoids carrying a long object through unfamiliar rooms must navigate narrow passages, coordinate their motions, and maintain stable support. Existing methods typically rely on external tracking or prescribed motion guidance. We propose EgoCo, a hierarchical framework that organizes navigation and coordination around the shared object using onboard LiDAR, proprioception, and inter-robot communication. A situation-centric planner selects object waypoints from egocentric perception through privileged imitation and reinforcement learning, without requiring a prior map or route. For coordination, Kinematic-Consensus RL combines object-motion proposals and uses rigid-body kinematics to derive compatible robot commands, with learned corrections for slippage and tracking errors. A low-level controller trained for carrying executes these commands while maintaining balance and steady load support. Experiments on 2,000 simulated routes across ten multi-room layouts, together with real-world deployment on two Unitree G1 humanoids, demonstrate the effectiveness of EgoCo without external tracking.
