---
title: "Infinite Gaze Generation for Videos with Autoregressive Diffusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.24938"
tags: ["注视预测", "自回归扩散", "长时域"]
---

# Infinite Gaze Generation for Videos with Autoregressive Diffusion

提出自回归扩散框架，实现任意长度视频的无限时域原始注视轨迹生成。

[阅读原文](https://arxiv.org/abs/2603.24938)

## 内容

arXiv:2603.24938v2 Announce Type: replace
Abstract: Predicting human gaze in video is fundamental to advancing scene understanding and multimodal interaction. While traditional saliency maps provide spatial probability distributions and scanpaths offer ordered fixations, both abstractions often collapse the fine-grained temporal dynamics of raw gaze. Furthermore, existing models are typically constrained to short-term windows ($\approx$ 3-5s), failing to capture the long-range behavioral dependencies inherent in real-world content. We present a generative framework for infinite-horizon raw gaze prediction in videos of arbitrary length. By leveraging an autoregressive diffusion model, we synthesize gaze trajectories characterized by continuous spatial coordinates and high-resolution timestamps. Our model is conditioned on a saliency-aware visual latent space. Quantitative and qualitative evaluations demonstrate that our approach significantly outperforms existing approaches in long-range spatio-temporal accuracy and trajectory realism.
