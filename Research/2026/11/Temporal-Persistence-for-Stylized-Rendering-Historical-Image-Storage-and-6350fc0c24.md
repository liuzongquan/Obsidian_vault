---
title: "Temporal Persistence for Stylized Rendering: Historical Image Storage and Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28114"
tags: ["风格化渲染", "运动模糊", "Godot"]
---

# Temporal Persistence for Stylized Rendering: Historical Image Storage and Reconstruction

复现《塞尔达传说》式运动模糊效果，在Godot中比较历史图像存储与重建策略的存储与耗时开销。

[阅读原文](https://arxiv.org/abs/2611.28114)

## 内容

arXiv:2611.28114v1 Announce Type: cross
Abstract: The overlapping silhouettes and gradual fading in The Legend of Zelda: Majora's Mask (released April 27, 2000) produce a distinctive depiction of motion blur, in which earlier scene states remain visible as part of the current image. Reproducing this appearance in a modern renderer involves decisions about when historical images are sampled, how their contributions are retained, and how the resulting history can be represented within the available memory and processing budget. In this paper, we investigate these decisions through complete image histories, shared image regions, and selectively retained pixel changes, using Godot engine implementations evaluated against independently composited references. For a ten-image history sampled at 20 Hz on an NVIDIA GeForce RTX 3060 Ti, half-float storage halves history allocation and reduces median storage-pass duration by factors of 2.40 at 720p and 1.73 at 1080p, preserving the supplied source precision. The adaptive experiments examine how memory savings depend on reconstruction metadata and allocation, including a sparse representation that reduces allocation by 83.81% at low resolution with 445.25 times the GPU duration.
