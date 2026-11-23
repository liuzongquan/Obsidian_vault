---
title: "EAST: Event-Anchored Surface Transport for Event-Based Gaussian Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27224"
tags: ["EAST", "事件相机", "高斯重建"]
---

# EAST: Event-Anchored Surface Transport for Event-Based Gaussian Reconstruction

提出事件锚定的表面传输方法，将事件约束SDF与高斯渲染耦合以提升表面精度。

[阅读原文](https://arxiv.org/abs/2611.27224)

## 内容

arXiv:2611.27224v1 Announce Type: new
Abstract: Event-supervised Gaussian reconstruction combines the high temporal resolution and wide dynamic range of event cameras with efficient explicit rendering. However, recovering a continuous surface remains difficult: changes in rendered appearance can compensate for depth errors while preserving the predicted brightness changes. We introduce Event-Anchored Surface Transport (EAST), which couples an event-constrained signed distance field to Gaussian rendering. Triangulation-supported candidates anchor the zero set, while normal flow measured from event timing constrains ray-surface intersection depths. Gaussian centers receive bounded corrections from the descriptor difference between the live field and a frozen initial reference. The correction is zero at initialization, yet transmits image gradients to the live field. Experiments on PAEv3D and NeRF Synthetic show improved surface accuracy and reference-view rendering over Gaussian baselines, together with efficient mesh extraction from the learned field.
