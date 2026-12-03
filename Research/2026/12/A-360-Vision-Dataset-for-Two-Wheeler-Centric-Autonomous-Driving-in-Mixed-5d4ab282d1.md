---
title: "A 360 Vision Dataset for Two-Wheeler-Centric Autonomous Driving in Mixed Traffic"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35802"
tags: ["Indi2Go", "环视数据集", "印度交通"]
---

# A 360 Vision Dataset for Two-Wheeler-Centric Autonomous Driving in Mixed Traffic

发布电动踏板车六路环视印度混合交通数据集Indi2Go，含1080场景、近6万六摄关键帧并给出检测与规划基线。

[阅读原文](https://arxiv.org/abs/2611.35802)

## 内容

arXiv:2611.35802v2 Announce Type: replace-cross
Abstract: A scooter observes traffic from a low viewpoint that tilts through turns, with nearby road users visible beside and behind the rider. We introduce Indi2Go, a dataset of Indian mixed traffic collected from an electric scooter equipped with six calibrated external RGB cameras covering the front, sides, and rear. From approximately nine hours of raw recordings, we curate 1,080 scenes from 69 independent recordings, comprising 59,657 timestamped six-camera keyframes and 1.43 million images including intermediate sweeps. The dataset pairs these observations with camera calibration, timestamped ego poses estimated from GPS, IMU, and visual--inertial odometry, and recording-disjoint training, validation, and test splits. On 1,736 test windows from 14 held-out recordings, a multilayer perceptron using two seconds of offline ego-pose history reduces three-second average displacement error from 3.684m for constant velocity to 3.327m. A pose-history classifier attains 0.643 macro-F1 for lateral-motion anticipation, compared with 0.394 for the constant-turn-rate velocity baseline. We benchmark 2D object detection on 200 scenes with human-verified bounding boxes across 38 classes. We also evaluate monocular depth consistency against a road-plane reference and zero-shot transfer of car-trained detection and planning models.
