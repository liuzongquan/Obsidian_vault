---
title: "Gen Through the Lens: Camera-Controllable Video Generation via Cross-Coordinate Conditioning Fusion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15900"
tags: ["视频生成", "相机可控", "坐标系融合"]
---

# Gen Through the Lens: Camera-Controllable Video Generation via Cross-Coordinate Conditioning Fusion

提出Gen Through the Lens框架，融合相机、世界、物体三坐标系实现可控图像到视频生成。

[阅读原文](https://arxiv.org/abs/2610.15900)

## 内容

arXiv:2610.15900v1 Announce Type: cross
Abstract: We present Gen Through the Lens, a camera-controllable image-to-video generation framework that synthesizes videos from a given reference image while enabling realistic and physically consistent camera operations. Unlike previous models that treat camera motion as abstract conditioning or rely on a single coordinate system, our approach explicitly decomposes and fuses control signals across three coordinate spaces: the camera coordinate (modeled by intrinsic parameters), the world coordinate (represented by spatial geometry hints), and the object coordinate (described by 3D bounding boxes of target subjects). Through cross-coordinate conditioning fusion, these heterogeneous cues are unified to guide the generative process, enabling precise control of camera motion, focus, and framing while preserving temporal and spatial coherence. Extensive experiments demonstrate that our method produces controllable and visually consistent results across diverse camera operations, outperforming existing approaches in both realism and editability.
