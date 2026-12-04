---
title: "When and What to Match in Diffusion-Based Point Tracking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.04619"
tags: ["点跟踪", "视频扩散特征", "单头读出"]
---

# When and What to Match in Diffusion-Based Point Tracking

分析视频扩散模型特征用于点跟踪，发现潜在时间戳偏移需校准且单头优于整层描述子，据此设计免训练跟踪器在三个骨干与三个基准上提升PCK 10.2-28.0点。

[阅读原文](https://arxiv.org/abs/2512.04619)

## 内容

arXiv:2512.04619v3 Announce Type: replace
Abstract: Pretrained video diffusion models can support downstream visual perception with spatiotemporal features learned for generation. Joint denoising encourages these models to relate scene appearance across frames. Point tracking tests how precisely these features localize the same physical point over time. Controlled translations reveal that video variational autoencoder (VAE) latents can represent earlier scene states than their timestamps suggest. On a fixed sequence of per-frame features, advancing the readout raises Wan2.1's percentage of correct keypoints (PCK) by 10.2 percentage points on DAVIS. After temporal calibration, representative attention heads favor the corresponding point, the target object region, or the original query coordinates. In every layer of the two backbones examined, at least one head outperforms the whole-layer descriptor. Trimming high-frequency positional channels reduces accuracy near the query and improves it at larger displacements. These findings guide a training-free tracker that matches calibrated single-head keys with displacement-dependent channel trimming. Across three backbones and three benchmarks, this readout improves PCK by 10.2-28.0 percentage points over the matched baseline.
