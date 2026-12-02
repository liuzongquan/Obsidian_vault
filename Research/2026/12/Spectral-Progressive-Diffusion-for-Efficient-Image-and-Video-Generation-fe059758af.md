---
title: "Spectral Progressive Diffusion for Efficient Image and Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.18736"
tags: ["谱渐进扩散", "分辨率增长", "生成加速"]
---

# Spectral Progressive Diffusion for Efficient Image and Video Generation

沿去噪轨迹渐进增长分辨率，配合谱噪声扩展与由功率谱推导的分辨率计划，在图像与视频生成上实现免训练加速。

[阅读原文](https://arxiv.org/abs/2605.18736)

## 内容

arXiv:2605.18736v4 Announce Type: replace
Abstract: Diffusion models have been shown to implicitly generate visual content autoregressively in the frequency domain, where low-frequency components are generated earlier in the denoising process while high-frequency details emerge only in later timesteps. This structure offers a natural opportunity for efficient generation, as high-resolution computation on noise-dominated frequencies is largely redundant. We propose Spectral Progressive Diffusion, a general framework that progressively grows resolution along the denoising trajectory of pretrained diffusion models. To this end, we develop a spectral noise expansion mechanism and derive an optimal resolution schedule from the model's power spectrum. Our framework supports training-free acceleration and a novel fine-tuning recipe that further improves efficiency and quality. We demonstrate significant speedups on state-of-the-art pretrained image and video generation models while preserving visual quality.
