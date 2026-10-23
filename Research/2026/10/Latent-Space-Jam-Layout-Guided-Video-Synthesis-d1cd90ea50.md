---
title: "Latent Space Jam: Layout Guided Video Synthesis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30390"
tags: ["视频扩散", "免训练", "布局控制"]
---

# Latent Space Jam: Layout Guided Video Synthesis

免训练两阶段利用预训练视频扩散模型，按粗布局控制物体位置与运动。

[阅读原文](https://arxiv.org/abs/2610.30390)

## 内容

arXiv:2610.30390v1 Announce Type: new
Abstract: Adding control to video generation often requires training, which demands additional computational resources, data, or architectural changes. We propose a training-free approach that utilizes pretrained video diffusion models to control object layout and motion using coarse layouts. Our method operates in two passes: first, it steers spatiotemporal placement through prompt-guided cross-attention to produce a coarse visual guide; second, this guide conditions the same model to generate a high-quality, layoutconsistent video. The approach enables coordinated motion with strong temporal consistency, supporting diverse trajectories and object interactions without additional training. Extensive experiments show that our method consistently outperforms prior work in overlap and trajectory accuracy, as well as visual quality across static, dynamic, and multi-object scene settings.
