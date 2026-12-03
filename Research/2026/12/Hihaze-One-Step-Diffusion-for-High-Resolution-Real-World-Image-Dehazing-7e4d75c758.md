---
title: "Hihaze: One-Step Diffusion for High-Resolution Real-World Image Dehazing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.25832"
tags: ["Hihaze", "一步扩散", "图像去雾"]
---

# Hihaze: One-Step Diffusion for High-Resolution Real-World Image Dehazing

论文提出一步扩散去雾框架 Hihaze，含雾感知调制与免训练分块融合，在多个基准取得更高 PSNR 与速度。

[阅读原文](https://arxiv.org/abs/2610.25832)

## 内容

arXiv:2610.25832v3 Announce Type: replace
Abstract: Recently, diffusion models have shown promising performance in real-world image dehazing. However, restoring high-resolution images remains challenging due to spatially non-uniform haze and inconsistent predictions across local patches. To address these issues, we propose Hihaze, a one-step diffusion framework for high-resolution real-world dehazing. Hihaze adopts two haze-aware modulation modules: attentive skip compensation (ASC) and a spatial degradation adapter (SDA). ASC selectively transfers reliable encoder information to the variational autoencoder (VAE) decoder, preserving structural details while suppressing haze-degraded features. SDA extracts multi-scale spatial degradation representations and injects them into the U-Net to guide restoration according to local haze variations. Furthermore, we design a training-free global-guided patch fusion (GPF) method. It uses a global prediction from the downsampled full image to align patch appearance and downweight unreliable predictions before applying structure-guided detail compensation. Notably, this training-free design also makes GPF a plug-and-play module for other dehazing models. Experiments across six dehazing benchmarks show that Hihaze surpasses state-of-the-art approaches in both visual quality and inference speed. Specifically, it delivers PSNR improvements of 3.62 dB on Dense-Haze and 3.69 dB on NH-HAZE compared with the strongest baselines. Code: https://github.com/zhengchen1999/Hihaze.
