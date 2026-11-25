---
title: "ViTrail: Transmission-Inference Co-Design for Vision Transformer-Based Mobile Video Analytics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.21362"
tags: ["ViTrail", "ViT推理", "移动视频分析"]
---

# ViTrail: Transmission-Inference Co-Design for Vision Transformer-Based Mobile Video Analytics

提出传输与ViT推理协同设计的移动视频分析系统，共享混合分辨率表示，端到端卸载延迟中位数降38%。

[阅读原文](https://arxiv.org/abs/2601.21362)

## 内容

arXiv:2601.21362v2 Announce Type: replace-cross
Abstract: Edge-assisted mobile video analytics (MVA) relies on a tight device-edge feedback loop in which captured frames are transmitted for remote inference and the returned results are rendered on the mobile device. Many existing systems optimize frame transmission while treating server-side inference as a fixed cost. This separation becomes inefficient for vision transformer (ViT)-based dense prediction, where high-resolution inputs simultaneously increase network traffic and server computation. We present ViTrail, which co-designs transmission and ViT inference through a shared mixed-resolution representation. The device preserves task-relevant regions at full resolution and downsamples less informative regions before encoding. The server tokenizes each region at its transmitted resolution, so the same regional resolution assignment reduces both the upload payload and the number of tokens processed by the ViT. For dense prediction, ViTrail aligns regions with ViT patches and attention windows and restores a regular feature grid at a configurable stage. At runtime, it selects regional downsampling, compression quality, and the restoration point to maximize predicted installation accuracy, the accuracy of the rendered result when a new remote result is first used for rendering. We build a fully functional prototype on commodity mobile and edge devices and evaluate it in real time across 300 video-trace pairs with real-world 4G/5G traces. ViTrail achieves the highest mean rendering accuracy among the evaluated systems and leads each baseline on 81% to 95% of pairs, while reducing median end-to-end offloading latency by 38% against the most accurate baseline.
