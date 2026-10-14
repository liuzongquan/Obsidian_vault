---
title: "All-St3R SLAM: Real-time RGB Dynamic SLAM with Pixel-wise Motion Masking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16143"
tags: ["All-St3R", "动态SLAM", "像素级掩码"]
---

# All-St3R SLAM: Real-time RGB Dynamic SLAM with Pixel-wise Motion Masking

提出实时RGB动态SLAM，用DUSt3R与All-Tracker像素级运动掩码，达约10FPS。

[阅读原文](https://arxiv.org/abs/2610.16143)

## 内容

arXiv:2610.16143v1 Announce Type: new
Abstract: SLAM (Simultaneous Localization and Mapping) is a core technology in autonomous systems that enables them to estimate their own position and build a map of unknown environments simultaneously. SLAM systems in dynamic environments are of great practical importance. However, existing dynamic SLAM approaches still have several limitations like over-removal and high computational costs. To address these limitations, we propose a real-time RGB Dynamic SLAM framework that precisely removes moving objects at the pixel level without relying on predefined labels or segmentation models. Our system combines pixel motion predicted by ego-motion using DUSt3R with point tracking from All-Tracker, removing only actually moving pixels by analyzing discrepancies between the two motion sources. Unlike object-level masking methods, our approach eliminates only currently moving regions, allowing temporarily static parts to be utilized for tracking. Operating at approximately 10 FPS, the system achieves real-time performance on standard 30 FPS video streams by subsampling every 3 frames. Relying solely on RGB inputs, this significantly improves upon state-of-the-art dense dynamic SLAM approaches (0.5-3 FPS), presenting a highly practical solution.
