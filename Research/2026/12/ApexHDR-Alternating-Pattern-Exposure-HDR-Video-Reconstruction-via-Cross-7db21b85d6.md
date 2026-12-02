---
title: "ApexHDR: Alternating-Pattern Exposure HDR Video Reconstruction via Cross-Exposure Guided Interpolation and Denoising"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00878"
tags: ["ApexHDR", "交替曝光", "HDR视频"]
---

# ApexHDR: Alternating-Pattern Exposure HDR Video Reconstruction via Cross-Exposure Guided Interpolation and Denoising

ApexHDR用跨曝光引导的插值与去噪重建交替曝光HDR视频，在双曝光与三曝光设置多数指标上超过现有方法。

[阅读原文](https://arxiv.org/abs/2612.00878)

## 内容

arXiv:2612.00878v1 Announce Type: new
Abstract: Alternating-exposure video captures one exposure per frame, so each HDR frame must be reconstructed from a reference frame and from neighbors captured at another time and exposure. Most methods align the neighbors to the reference and merge them. They search for correspondences exactly where the reference is clipped or buried in noise, and leave the reference noise to a fusion without a clean candidate at the reference exposure. We propose ApexHDR, which reconstructs each frame in three steps and lets the other exposure guide interpolation and denoising. Cross-exposure guided interpolation synthesizes the missing exposure at the reference time by matching the two same-exposure neighbors against each other, anchored on the reference. Cross-exposure guided denoising then corrects the captured reference with the interpolated frame and the warped neighbors as guides. The interpolated frame and the denoised reference are supervised at their own exposures, so missing content and noise are addressed before a per-pixel fusion weights the candidates. ApexHDR surpasses the published methods on most measures in both the two-exposure and the three-exposure settings.
