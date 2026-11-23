---
title: "Raysemble: Metric 3D Bone Reconstruction from a Single X-ray"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.16869"
tags: ["Raysemble", "单X光重建", "骨骼重建"]
---

# Raysemble: Metric 3D Bone Reconstruction from a Single X-ray

提出Raysemble，从单张X光分离形状与位置重建八块腰椎骨盆骨骼；23名患者43次CT上Dice 65.24%、HD95 9.09mm。

[阅读原文](https://arxiv.org/abs/2611.16869)

## 内容

arXiv:2611.16869v3 Announce Type: replace
Abstract: Raysemble reconstructs eight lumbar and pelvic bones from a single X-ray by separating shape and placement. Each 3D query samples regional and global features at its image projection. A shared decoder predicts normalized bone shapes. Predicted depth and camera geometry determine 3D centers and scales for resampling these shapes onto a common grid in millimeters. Evaluation uses 23 held-out patients with 43 CT scans, each generating one simulated anteroposterior radiograph. Without rigid alignment to CT,Raysemble leads 15 evaluated methods, averaging 65.24% Dice, 9.09 mm HD95, and 3.32 mm ASSD over three random seeds. With identical inputs, it improves Dice over VolumeNeRF by 5.86 percentage points.
