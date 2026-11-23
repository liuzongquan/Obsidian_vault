---
title: "FIRE3D: Feed-forward Interactive 3D Scene Reconstruction Within A Minute"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.08848"
tags: ["FIRE3D", "前馈3D重建", "可交互场景"]
---

# FIRE3D: Feed-forward Interactive 3D Scene Reconstruction Within A Minute

提出FIRE3D，从单图或视频在1分钟内前馈重建最多12个带纹理实例的可交互3D场景资产，无需测试时优化。

[阅读原文](https://arxiv.org/abs/2609.08848)

## 内容

arXiv:2609.08848v3 Announce Type: replace
Abstract: We present FIRE3D, a unified framework that transforms a single RGB image or casual video into interactable 3D scene assets for games and interactive applications in under a minute for up to twelve textured instances including preprocessing. At the core of FIRE3D is a feed-forward inference pipeline that predicts a compositional scene representation from posed RGB-D observations estimated from the RGB capture, including the 6-DoF pose, bounding box, mesh, and texture for detected objects. By modeling the scene as a collection of discrete entities, FIRE3D produces amodal object assets that can be independently edited and used in interactive applications. Our framework requires no test-time optimization, runs substantially faster than the compared reconstruction systems, and provides object-level completeness beyond existing feed-forward 3D approaches. We demonstrate leading detection accuracy, strong geometry reconstruction, and competitive rendering quality on the evaluated benchmarks, with substantial runtime gains.
