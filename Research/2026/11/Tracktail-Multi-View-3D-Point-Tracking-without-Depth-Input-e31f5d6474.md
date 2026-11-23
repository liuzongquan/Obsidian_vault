---
title: "Tracktail: Multi-View 3D Point Tracking without Depth Input"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26779"
tags: ["Tracktail", "3D点跟踪", "无深度输入"]
---

# Tracktail: Multi-View 3D Point Tracking without Depth Input

提出无需深度输入的多视图3D点跟踪架构，在三个基准上超越依赖估计深度的方法。

[阅读原文](https://arxiv.org/abs/2611.26779)

## 内容

arXiv:2611.26779v1 Announce Type: new
Abstract: We introduce Tracktail, a novel architecture designed to efficiently track query points in 3D from multiple calibrated views without any depth input. Our architecture separates the task as a per-camera video encoding of features and a per-query decoder. Notably, camera cross-attention is only performed across queries in the decoder, allowing for efficient inference (7 FPS and less than 4 GB memory for 10 views and 100 query points). We further introduce a per-camera scene scale computed from camera geometry, which allows us to normalize inputs and predictions appropriately across a vast variety of dataset scales. We train on a synthetic Multi-View Kubric dataset as well as a novel Multi-View Point Odyssey benchmark dataset, which consists of synthetic renders of humans and animals across 499 frames. Tracktail achieves state-of-the-art results on the Panoptic Studio, DexYCB, and Multi-View Kubric benchmarks, outperforming methods that rely on estimated depth. Tracktail also demonstrates a strong ability to maintain accurate tracking over longer ranges compared to existing methods. Our code, data, and weights are publicly available: https://ai-hhmi.github.io/tracktail/
