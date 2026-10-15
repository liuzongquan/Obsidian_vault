---
title: "Why 3D Reconstruction Breaks Down on Under-Ice AUV Video, and How to Predict It"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19993"
tags: ["冰下AUV", "3D重建", "失败预测"]
---

# Why 3D Reconstruction Breaks Down on Under-Ice AUV Video, and How to Predict It

在冰下AUV视频上对比四类3D重建模型均失败，归因于小基线深度比并提出可在数分钟内预警失败的检测系统。

[阅读原文](https://arxiv.org/abs/2610.19993)

## 内容

arXiv:2610.19993v1 Announce Type: new
Abstract: Reconstruction of 3D structures using under-ice AUV video footage has been inaccurate, although it is not certain whether this is due to shortcomings in the methods or an inherent deficiency of the capture system. We test four different models for reconstruction on the same Antarctic under-ice AUV video (Icefin, Kamb Ice Stream): classical feature matching SfM, differentiable photometric splatting, volumetric depth fusion, and a pose-free feed-forward foundation model. All four fail, each in a distinct way: near-total registration yielding almost no structure, geometrically broken output despite healthy photometric metrics, a persistent coverage artifact, and unstable cross-chunk scale. We show that all four are consistent with the same capture regime, a small camera-baseline-to-scene-depth ratio. Following our analysis, we propose a detection system that flags this type of failure in minutes, rather than hours of wasted compute.
