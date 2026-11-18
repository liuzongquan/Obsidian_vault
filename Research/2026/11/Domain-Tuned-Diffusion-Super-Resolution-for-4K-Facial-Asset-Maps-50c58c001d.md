---
title: "Domain-Tuned Diffusion Super-Resolution for 4K Facial Asset Maps"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21890"
tags: ["超分", "人脸资产", "SDXL"]
---

# Domain-Tuned Diffusion Super-Resolution for 4K Facial Asset Maps

用LoRA与Tile ControlNet微调SDXL做4K面部贴图超分，albedo LPIPS由0.21降至0.08。

[阅读原文](https://arxiv.org/abs/2611.21890)

## 内容

arXiv:2611.21890v1 Announce Type: cross
Abstract: Physically based facial assets require 4K albedo and displacement maps for cinematic close-ups, yet generative pipelines commonly produce them at only 1K. Naively applying photographic super-resolution is a poor fit: facial UV maps have domain-specific statistics, and displacement is a scalar height field whose errors directly distort geometry. We present a domain-tuned diffusion upscaler for 4x (1024 to 4096) facial asset super-resolution. Starting from a bilinearly upsampled map, we adapt a frozen SDXL backbone per modality with lightweight LoRA modules, while a Tile ControlNet preserves input structure as the diffusion prior restores pore- and wrinkle-scale detail. On held-out maps, our method produces sharper, more faithful detail than bilinear and off-the-shelf GAN and diffusion super-resolvers, reducing albedo LPIPS from 0.21 to 0.08 while avoiding misplaced or excessive displacement relief. These results show that lightweight domain adaptation can produce render-ready 4K facial asset maps without a custom super-resolution architecture.
