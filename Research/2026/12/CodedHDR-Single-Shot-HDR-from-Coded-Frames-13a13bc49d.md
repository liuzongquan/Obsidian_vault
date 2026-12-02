---
title: "CodedHDR: Single-Shot HDR from Coded Frames"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00855"
tags: ["CodedHDR", "单帧HDR", "扩散先验"]
---

# CodedHDR: Single-Shot HDR from Coded Frames

CodedHDR用预训练扩散先验与物理似然从单张编码RAW帧重建HDR，PSNR-PU较最佳LDR方法提升11.0dB。

[阅读原文](https://arxiv.org/abs/2612.00855)

## 内容

arXiv:2612.00855v1 Announce Type: new
Abstract: We present CodedHDR, a single-shot high dynamic range (HDR) imaging technique that reconstructs scene radiance from one coded RAW frame, which interleaves long- and short-exposure pixels. Existing single-shot methods either convert one low dynamic range (LDR) image to HDR, relying on learned priors to hallucinate the content lost to clipping and noise, or recover HDR from a coded exposure by interpolation or with hand-crafted priors, which lose fine detail. CodedHDR pairs a pretrained diffusion prior with a physics-informed likelihood that models signal- and exposure-dependent noise and saturation. On synthesized coded frames, it improves PSNR-PU by 11.0 dB over the best LDR-based method and by 3.1 dB over the best coded-exposure method. By further modeling scene motion during the long exposure, CodedHDR recovers sharp HDR video and, on rendered clips, improves PSNR-PU by 6.9 dB over the best LDR-to-HDR video method and by 3.1 dB over HDRFlow, which merges three alternating-exposure frames. To validate our approach on real data, we capture and release 27 coded RAW videos from a Sony IMX378. Code and data are available at https://github.com/Prsteps/CodedHDR.
