---
title: "LoC-IN: Real-Time Localization of Cameras in Neural Rendered Prior LiDAR Maps"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.16349"
tags: ["LoC-IN", "相机定位", "神经渲染"]
---

# LoC-IN: Real-Time Localization of Cameras in Neural Rendered Prior LiDAR Maps

提出在彩色LiDAR点云中实时定位相机的方法，用神经渲染缩小合成与真实域差，ScanNet++上优于现有SLAM。

[阅读原文](https://arxiv.org/abs/2511.16349)

## 内容

arXiv:2511.16349v2 Announce Type: replace
Abstract: Accurate camera localization is crucial for robotics and Extended Reality (XR), enabling reliable navigation and alignment of virtual and real content. Existing visual methods often suffer from drift, scale ambiguity, and depend on fiducials or loop closure. This work introduces a real-time method for localizing a camera within a pre-captured, highly accurate colored LiDAR point cloud. By rendering synthetic views from this cloud, 2D-3D correspondences are established between live frames and the point cloud. A neural rendering technique narrows the domain gap between synthetic and real images, reducing occlusion and background artifacts to improve feature matching. The result is drift-free camera tracking with correct metric scale in the global LiDAR coordinate system. Two real-time variants are presented: Online Render and Match (R&M), and Prebuild and Localize (P&L). We demonstrate improved results on the ScanNet++ dataset and outperform existing SLAM pipelines.
