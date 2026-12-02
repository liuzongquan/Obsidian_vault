---
title: "Monocular Navigation Relative to Unknown Spacecraft Using a Transformer-Aided Kalman Filter"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.07231"
tags: ["MSCKF", "单目位姿估计", "航天器导航"]
---

# Monocular Navigation Relative to Unknown Spacecraft Using a Transformer-Aided Kalman Filter

结合Transformer与多状态约束卡尔曼滤波，仅用单目图像估计未知航天器相对位姿。

[阅读原文](https://arxiv.org/abs/2610.07231)

## 内容

arXiv:2610.07231v2 Announce Type: replace-cross
Abstract: This work presents a novel learning-based pipeline for pose estimation of uncooperative and unknown spacecraft using only monocular images from a single servicer. The approach combines a transformer-based neural network with a Multi-State Constraint Kalman Filter (MSCKF) to estimate the pose (i.e., position and orientation of the target spacecraft relative to the camera) throughout rendezvous and proximity operations. Unlike existing vision-based methods that require prior knowledge of the target shape or inertia properties, or rely on additional sensing modalities such as depth, lidar, or stereo, the proposed pipeline generalizes to previously unseen spacecraft using a single monocular camera. The transformer network estimates the odometry, the change in pose between images up to scale, from SuperPoint features matched by LightGlue. Because the camera is monocular, the range is not estimated: the filter tracks the relative orbit up to scale, and a separate study shows the range becomes observable with known orbit maneuvers. The method is trained and evaluated on a re-rendered high-resolution version of the SPE3R dataset, which includes synthetic images of 103 spacecraft. Eleven of these spacecraft are held out during training to evaluate the generalization to unseen targets. Monte Carlo simulations are then used to evaluate the navigation pipeline on rendered trajectories of the held out spacecraft. The network is further evaluated on the SHIRT trajectories with rendered and hardware-in-the-loop images, where it retains a 4-6 fold advantage in the median translation direction error over a classical baseline. The results demonstrate that learned vision pipelines as a front-end for Kalman filters provide median errors of 2.5{\deg} in attitude and 0.9% of range in the scale-normalized ROE when navigating about unknown targets.
