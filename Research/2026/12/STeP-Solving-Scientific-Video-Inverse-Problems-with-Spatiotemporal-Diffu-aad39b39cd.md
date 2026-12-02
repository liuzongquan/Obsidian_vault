---
title: "STeP: Solving Scientific Video Inverse Problems with Spatiotemporal Diffusion Priors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2504.07549"
tags: ["STeP", "视频扩散先验", "逆问题"]
---

# STeP: Solving Scientific Video Inverse Problems with Spatiotemporal Diffusion Priors

用时空扩散先验替代启发式帧耦合，黑洞视频重建PSNR提升2.62 dB，动态MRI 8倍加速下提升3.83 dB。

[阅读原文](https://arxiv.org/abs/2504.07549)

## 内容

arXiv:2504.07549v3 Announce Type: replace
Abstract: In scientific video inverse problems, such as black hole video reconstruction and dynamic MRI, a video of a dynamic phenomenon must be recovered from sparse, indirect measurements. These measurements alone often cannot determine how the scene evolves over time. Diffusion-based video solvers that apply an image diffusion prior to each frame and couple the frames through heuristics, such as shared or flow-warped noise, struggle when the measurements carry little information about the temporal evolution. We present STeP, a plug-and-play approach that replaces these heuristics with a spatiotemporal diffusion prior learned from data. STeP builds the prior with standard video diffusion techniques, extending a latent image diffusion model with temporal layers and fine-tuning it jointly on images and a limited number of videos, and pairs it with an existing posterior sampler. On black hole video reconstruction from simulated Event Horizon Telescope observations, STeP improves PSNR by 2.62 dB over the strongest image diffusion baseline, recovers temporal dynamics that the baselines miss, and produces distinct reconstructions that fit the data comparably well. Joint training with images helps at every training-set size we test. On dynamic MRI, the same recipe improves PSNR by 3.83 dB over the strongest baseline at 8x acceleration.
