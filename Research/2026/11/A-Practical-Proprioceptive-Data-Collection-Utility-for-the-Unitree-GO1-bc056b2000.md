---
title: "A Practical Proprioceptive Data Collection Utility for the Unitree GO1"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 63
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26146"
tags: ["Unitree GO1", "数据采集", "四足机器人"]
---

# A Practical Proprioceptive Data Collection Utility for the Unitree GO1

发布开源图形工具，便于从Unitree GO1采集关节、IMU与足力等本体感知数据而无需ROS。

[阅读原文](https://arxiv.org/abs/2611.26146)

## 内容

arXiv:2611.26146v1 Announce Type: cross
Abstract: The Unitree Go1 is a widely used platform for legged robotics research, yet collecting proprioceptive data from it is unnecessarily difficult: the Unitree SDK is sparsely documented, and ROS1 (Robot Operating System), the Go1's native middleware, is fully deprecated. We present an open-source graphical utility that enables researchers to reliably record proprioceptive data from the Go1, including joint states, IMU (Inertial Measurement Unit) readings, foot force sensor data, and gyroscope measurements, without requiring ROS expertise. The tool provides a simple GUI (Graphical User Interface) for starting, stopping, and labeling recordings in real time. The contribution of this paper is the collection utility. We characterize the acquisition quality of 51 recordings collected with it, including the achieved sampling rate and repeated samples. As a secondary, deliberately modest check that the data is useful, we train a terrain classifier on it. The results are weak: a Temporal Convolutional Network reaches about 38% accuracy on held-out recordings across ten terrain classes (10% would be chance), and a window-level split that ignores recording boundaries inflates the same measurement to about 99%. We report this as a demonstration that the logged signals carry terrain information, not as a competitive classifier. The utility is designed to lower the barrier to collecting Go1 proprioceptive data without ROS.
