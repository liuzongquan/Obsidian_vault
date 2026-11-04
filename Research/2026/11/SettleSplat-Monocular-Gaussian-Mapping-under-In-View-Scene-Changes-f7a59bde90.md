---
title: "SettleSplat: Monocular Gaussian Mapping under In-View Scene Changes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04195"
tags: ["SettleSplat", "高斯建图", "动态场景"]
---

# SettleSplat: Monocular Gaussian Mapping under In-View Scene Changes

提出单目高斯建图系统，在视角内物体变动下维持最新3D高斯地图。

[阅读原文](https://arxiv.org/abs/2611.04195)

## 内容

arXiv:2611.04195v1 Announce Type: new
Abstract: Online 3D Gaussian mapping enables fast and high-fidelity novel view synthesis, with broad applications in augmented reality, robotics, and autonomous systems. However, many current methods assume static scenes or filter out dynamics as outliers. In this paper, we study in-view scene changes where objects are manipulated in front of the camera within a single online sequence, unlike prior works that detect changes outside the camera view or between separate captures. This setting entangles transient and persistent dynamics, as objects can be distractors while moving and persistent once they settle. While recent studies start to address distractors by removing them for clean static background, in-view scene changes remain underexplored. To resolve this, we present SettleSplat, a monocular mapping system that maintains up-to-date 3D Gaussian maps under such changes. Specifically, we lift coarse per-pixel uncertainty into Gaussian dynamicity field, then prune transient ones. For persistent changes, we derive geometric contradictions weighted by parameter-free rendered depth uncertainty to separate true changes from under-optimized regions. On Bonn and Co-Fusion, SettleSplat achieves consistent 3D Gaussian maps, outperforming current baselines on both full images and change regions while maintaining comparable speed.
