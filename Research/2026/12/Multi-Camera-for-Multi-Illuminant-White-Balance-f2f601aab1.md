---
title: "Multi-Camera for Multi-Illuminant White Balance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05766"
tags: ["多摄白平衡", "多光源", "Transformer"]
---

# Multi-Camera for Multi-Illuminant White Balance

提出多视角Transformer融合手机后摄图像，实现无需配准的逐像素多光源白平衡。

[阅读原文](https://arxiv.org/abs/2612.05766)

## 内容

arXiv:2612.05766v1 Announce Type: new
Abstract: Multi-illuminant white balance from a single image remains challenging because recovering per-pixel illumination is highly ill-posed. The rear cameras on most smartphones offer an opportunity to address the problem with multiple images of the same scene. The extra views provide two complementary cues: wider fields of view that reveal light sources outside the primary view, and different spectral sensitivities that yield distinct responses to the same surface under the same light. We introduce a multi-view transformer that fuses all views with one joint attention block and performs per-pixel white balance of a designated primary view. The model needs no registration and handles any number of views at a fixed parameter count of just 164K, independent of the number of input views. Lacking multi-camera data with per-pixel ground truth, we simulate such data from an existing mixed-illuminant dataset. On simulated and real multi-illuminant camera pairs, our method reduces mean angular error by 25--35\% over the best multi-camera baseline. Code and data will be released upon acceptance.
