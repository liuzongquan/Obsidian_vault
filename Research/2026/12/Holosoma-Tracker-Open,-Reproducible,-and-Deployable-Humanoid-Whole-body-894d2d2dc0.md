---
title: "Holosoma-Tracker: Open, Reproducible, and Deployable Humanoid Whole-body Tracking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40248"
tags: ["Holosoma", "人形机器人", "全身跟踪"]
---

# Holosoma-Tracker: Open, Reproducible, and Deployable Humanoid Whole-body Tracking

开源可复现的人形机器人全身运动跟踪器，全局版本将根漂移降低约十倍。

[阅读原文](https://arxiv.org/abs/2611.40248)

## 内容

arXiv:2611.40248v1 Announce Type: cross
Abstract: Whole-body motion trackers turn human motion into commands for humanoid robots, and have become a core tool for teleoperation and data collection. In this work, we present Holosoma-Tracker, an open, reproducible, and deployable whole-body tracker for the Unitree G1. Holosoma-Tracker is open, as it is trained exclusively on public motion data, about 850 hours from five datasets, and the tracker is released with its code, checkpoints, and evaluation protocol. It is reproducible, as a single fixed protocol evaluates our trackers and nine released baselines under the same conditions. It is deployable, as we evaluate it on the real robot, both under motion capture and in a teleoperation study across operators and tasks. Its local version, Holosoma-Local, supports high-throughput teleoperation with a high success rate on the tasks that we test. Its global version, Holosoma-Global, additionally observes the world pose of the robot, and, on hardware, reduces the root drift of the local trackers about tenfold with motion capture and fivefold with lidar-inertial odometry. Finally, the recipe is general, as it trains a tracker not only with PPO, but also with the off-policy FastSAC and with the world-model-based SuperMimic.
