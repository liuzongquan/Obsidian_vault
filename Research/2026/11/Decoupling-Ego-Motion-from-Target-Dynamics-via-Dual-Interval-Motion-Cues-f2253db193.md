---
title: "Decoupling Ego-Motion from Target Dynamics via Dual-Interval Motion Cues for UAV Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.22605"
tags: ["无人机检测", "自运动补偿", "YOLOv8n"]
---

# Decoupling Ego-Motion from Target Dynamics via Dual-Interval Motion Cues for UAV Detection

提出视觉运动引导的无人机视频检测框架，用全局运动补偿与双区间运动注入提升YOLOv8n小目标表现。

[阅读原文](https://arxiv.org/abs/2605.22605)

## 内容

arXiv:2605.22605v2 Announce Type: replace-cross
Abstract: Object detection from Unmanned Aerial Vehicles (UAVs) is challenged by severe ego-motion, camera jitter, and large scale variations. While modern detectors perform well on static images, their direct application to UAV video often fails, particularly for small objects in dynamic scenes. Existing motion-based methods often rely on computationally expensive optical flow. We propose a vision-only motion-guided detection framework that decouples target motion from camera-induced disturbances. Homography-based Global Motion Compensation (GMC) first aligns adjacent frames. We then introduce a Dual-Interval Motion Extraction strategy that captures both short-term and long-term motion cues. To integrate these cues, a lightweight Dual-Interval Motion Injection (DIMI) module enhances feature representations within a Feature Pyramid Network. Experiments on the VisDrone-VID dataset demonstrate consistent improvements over the YOLOv8n baseline under severe ego-motion. Ablation studies further confirm the effectiveness of the dual-interval design and DIMI.
