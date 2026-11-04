---
title: "Camera Radar LiDAR Fusion via Point-Cloud Projection for Multi-Task Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03942"
tags: ["传感器融合", "点云投影", "RADIal"]
---

# Camera Radar LiDAR Fusion via Point-Cloud Projection for Multi-Task Learning

提出将高清雷达与激光雷达点云投影到前视图并与图像早期融合的多任务模型，在RADIal上同时做车辆检测与可行驶区域分割。

[阅读原文](https://arxiv.org/abs/2611.03942)

## 内容

arXiv:2611.03942v1 Announce Type: cross
Abstract: Autonomous vehicles require robust perception systems to operate safely under diverse environmental conditions. While cameras provide high-resolution visual data, their performance significantly degrades in low-light and adverse weather. High Definition (HD) radar offers superior reliability and angular resolution under such conditions but lacks rich visual feature recognition. LiDAR, though expensive, delivers highly precise distance measurements and dense point clouds. Each sensor exhibits unique trade-offs, necessitating the development of advanced sensor fusion algorithms to harness complementary strengths while minimizing computational complexity and maintaining accuracy. In this study, the proposed fusion architecture performs early fusion by combining camera images with perspective-view point cloud data from HD radar and LiDAR sensors. The proposed model is trained to detect vehicles and segment free drivable space simultaneously. Experiments are performed on the RADIal dataset where we demonstrate that fusing point cloud data with camera images in front-view surpasses the performances of the most recent standalone and fusion models.
