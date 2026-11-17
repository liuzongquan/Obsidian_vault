---
title: "Adversarial Tracking: Attacks on Image Sensors for Object Tracking in Autonomous Vehicles"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.17505"
tags: ["对抗攻击", "目标跟踪", "CARLA"]
---

# Adversarial Tracking: Attacks on Image Sensors for Object Tracking in Autonomous Vehicles

论文在CARLA中评测图像相关与无关对抗攻击对YOLO加SORT系列跟踪器的影响，YOLOv3跟踪器HOTA由约55%降至15%左右。

[阅读原文](https://arxiv.org/abs/2611.17505)

## 内容

arXiv:2611.17505v2 Announce Type: replace-cross
Abstract: Object Tracking systems estimate the motion of surrounding vehicles by linking detected objects across video frames. In particular, Tracking-By-Detection (TBD) systems combine object detectors with motion prediction and data association to maintain object identities over time. However, neural network-based detectors are vulnerable to adversarial attacks that perturb input images, and their impact on downstream trajectory estimation is not fully characterized by detection accuracy alone. Therefore, this paper evaluates image-specific and image-agnostic attacks on YOLOv3 and YOLOv4 detectors paired with SORT, Deep SORT, Strong SORT, and OC-SORT tracking systems. The evaluation uses a CARLA autonomous driving simulator and measures tracking quality through Multiple Object Tracking Accuracy (MOTA), Higher Order Tracking Accuracy (HOTA) and Identification F1 (IDF1). Under image-specific attacks, HOTA for YOLOv3-based trackers declines from 53.45-56.19% to 14.85-17.03%, while MOTA reaches -772.60% in the worst case. YOLOv4-based trackers exhibit greater robustness, while HOTA still declines to 25.06-26.86%. In addition, image-agnostic attacks can reduce the tracking accuracy using a single Universal Adversarial Perturbation (UAP), without generating a separate perturbation for individual frames.
