---
title: "CLIFT: Contrastive LiDAR Instance Features for 3D Pedestrian Tracking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20737"
tags: ["CLIFT", "LiDAR跟踪", "对比学习"]
---

# CLIFT: Contrastive LiDAR Instance Features for 3D Pedestrian Tracking

在3D激光雷达检测器体素特征上加实例对比目标实现跟踪，JRDB 3D榜HOTA达38.58居首。

[阅读原文](https://arxiv.org/abs/2611.20737)

## 内容

arXiv:2611.20737v1 Announce Type: new
Abstract: A social robot has to keep track of the people around it over time to plan its motion, a task handled by 3D multi-object tracking. For the LiDAR modality, trackers usually sit on top of a detector and link its detections across frames with a separate motion model or re-identification network. We instead show how a 3D LiDAR detector itself can be turned into a tracker by adding an instance-level contrastive objective on its intermediate voxel features. Each embedding is read from the voxels inside a detected box, and boxes are matched across frames by cosine similarity and the Hungarian algorithm, without a motion model. The detector backbone is fine-tuned together with this objective, which learns identity-aware features while leaving detection accuracy essen- tially intact. Because the method uses only the voxel features that Li- DAR detectors already produce, it is backbone-agnostic. On the JRDB 3D tracking leaderboard our LiDAR-only tracker ranks first on HOTA (38.58) and IDF1 (37.99), 13.04 and 9.30 points above the next pub- lished method, and second on MOTA and OSPA. Code is available at https://hermak56.github.io/CLIFT/.
