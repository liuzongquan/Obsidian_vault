---
title: "Winning Solution to UrbanTwin Sim2Real LiDAR Challenge 2026 (V2X-Real Track): Site-Calibrated Synthetic Data and Multi-Detector Fusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20431"
tags: ["V2X-Real", "LiDAR 3D检测", "合成数据"]
---

# Winning Solution to UrbanTwin Sim2Real LiDAR Challenge 2026 (V2X-Real Track): Site-Calibrated Synthetic Data and Multi-Detector Fusion

城市V2X路侧LiDAR挑战赛获胜方案，用CARLA合成数据训练多检测器并BEV融合，得分0.8947并列第一。

[阅读原文](https://arxiv.org/abs/2611.20431)

## 内容

arXiv:2611.20431v2 Announce Type: replace
Abstract: This work summarizes a winning solution for the UrbanTwin Sim2Real LiDAR Challenge (V2X-Real track) at the IEEE BigData Cup 2026. The primary objective is to train 3D detectors for vehicles, pedestrians, and trucks using only synthetic roadside LiDAR data, and to generate synthetic scans that are sufficiently realistic to be indistinguishable from real ones. A CARLA-based pipeline was developed and calibrated to the fixed sensor site, accurately modeling the range image, including no-return beams, based on unlabeled real development scans. A combined inference detector, utilizing multiple 3D detectors (VoxelNeXt, PV-RCNN, and SECOND) trained exclusively on synthetic data, was also proposed. Each scan was aligned to the synthetic ground plane and processed through the detectors at multiple ground heights. The resulting bounding boxes were fused using bird's-eye view (BEV) clustering, followed by class-specific post-processing to refine heading and box size and to filter low-confidence detections. The final submission tied for first place with a combined score of 0.8947. The ablation study demonstrated that per-scan ground leveling more than doubled the real-scan mAP, while fusing boxes across different heights and models further improved performance. The proposed work narrows the gap between synthetic and real LiDAR data for 3D object detection in urban V2X scenarios. Reproducible code is available at https://github.com/Arnavvvkumar/IEEE-BigData-2026-Cup---V2X-Track
