---
title: "Dusting the Phantom: Gaussian Allocation for Fading Dynamic Content"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.21302"
tags: ["FreeTimeGS", "高斯分配", "动态重建"]
---

# Dusting the Phantom: Gaussian Allocation for Fading Dynamic Content

为动态高斯重建增加种子注入与时间偏置重定位两种分配策略，改善小快目标和动态细纹理重建。

[阅读原文](https://arxiv.org/abs/2610.21302)

## 内容

arXiv:2610.21302v3 Announce Type: replace
Abstract: Dynamic Gaussian representations enable high-quality, real-time volumetric video, with FreeTimeGS standing out as a high-performing approach. Nevertheless, challenging motion remains a persistent issue in dynamic Gaussian reconstruction: small fast-moving objects may disappear, and fine textures in highly dynamic regions are often lost. In particular, simply training longer or using more Gaussians may still fail to recover small, fast-moving objects. We argue that these failures stem not from limited representational capacity alone, but also from where and when Gaussian primitives are allocated. To address these limitations, we augment FreeTimeGS with two Gaussian allocation strategies. First, Seed Injection identifies under-reconstructed dynamic regions using temporal appearance changes and reconstruction errors, then reinitializes low-opacity Gaussians at geometrically plausible 3D locations inferred from multi-view observations, independently of their previous locations. Second, Temporal Biased Relocation uses time-resolved optimization signals to guide the spatiotemporal placement of relocated Gaussians. Both strategies maintain a fixed Gaussian budget without modifying the underlying FreeTimeGS representation. Experiments across multiple dynamic-scene datasets demonstrate improved reconstruction quality, particularly for small, rapidly moving objects and fine appearance details in highly dynamic regions.
