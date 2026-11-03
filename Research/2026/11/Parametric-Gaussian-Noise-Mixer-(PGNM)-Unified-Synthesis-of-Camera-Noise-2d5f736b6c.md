---
title: "Parametric Gaussian Noise Mixer (PGNM): Unified Synthesis of Camera Noise and Film Grain"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.39868"
tags: ["PGNM", "相机噪声", "胶片颗粒"]
---

# Parametric Gaussian Noise Mixer (PGNM): Unified Synthesis of Camera Noise and Film Grain

提出PGNM参数化高斯噪声混合器，统一合成相机噪声与胶片颗粒。

[阅读原文](https://arxiv.org/abs/2610.39868)

## 内容

arXiv:2610.39868v2 Announce Type: replace
Abstract: Noise synthesis is commonly approached through physical models of image formation or neural networks trained to generate noisy images. We explore a middle ground: an explicit statistical model fitted directly from paired clean and noisy images. A normalized convolution correlates a Gaussian field across pixels and color channels, and a lookup maps each Gaussian value to a residual given the clean intensity. Because the field stays standard Gaussian, the two components are fitted separately, without reproducing the physical process or training a neural generator. With one formulation for camera noise from SIDD and simulated film grain from Newson, the model has the lowest average distribution and correlation errors on SIDD among the evaluated methods and remains competitive on film grain. A denoiser trained on its noise comes closest to one trained on real noise, and a 1080p frame renders in 10 ms on GPU.
