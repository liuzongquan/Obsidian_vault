---
title: "Harnessing Image Diffusion Prior for Photo-Realistic Video Restoration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22874"
tags: ["视频修复", "扩散先验", "时序一致"]
---

# Harnessing Image Diffusion Prior for Photo-Realistic Video Restoration

论文用图像扩散先验做视频修复，结合噪声重平衡与运动对齐噪声扭曲，提升细节与时序稳定性。

[阅读原文](https://arxiv.org/abs/2611.22874)

## 内容

arXiv:2611.22874v1 Announce Type: new
Abstract: Recent image generation models produce photo-realistic results with rich details, but transferring their powerful priors to video restoration remains difficult due to temporal inconsistency from stochastic detail synthesis. Existing video restoration methods improve temporal coherence but often sacrifice visual fidelity, leaving a gap between image-level quality and video-level stability. We propose a generative video restoration method that bridges this gap by enabling temporally consistent detail synthesis from image generation priors. Our method combines noise energy rebalancing to suppress structure-disturbing low-frequency stochasticity, motion-aligned noise warping to propagate details along object motion, a self-supervised denoising encoder to mitigate encoder-induced temporal uncertainty, and decoupled temporal attention to model cross-frame dependencies. Together, these components preserve fidelity, enhance fine-grained realism, and maintain temporal consistency. Extensive experiments show that our method substantially outperforms existing video restoration approaches in visual quality, detail richness, and temporal stability.
