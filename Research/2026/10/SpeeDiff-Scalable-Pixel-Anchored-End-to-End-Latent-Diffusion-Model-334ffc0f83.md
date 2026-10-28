---
title: "SpeeDiff: Scalable Pixel-Anchored End-to-End Latent Diffusion Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36419"
tags: ["SpeeDiff", "扩散模型", "端到端训练"]
---

# SpeeDiff: Scalable Pixel-Anchored End-to-End Latent Diffusion Model

提出SpeeDiff联合训练VAE与扩散模型，用Tweedie像素重建损失防止坍缩，ImageNet 256 FID 1.50。

[阅读原文](https://arxiv.org/abs/2610.36419)

## 内容

arXiv:2610.36419v1 Announce Type: new
Abstract: We present Scalable Pixel-anchored End-to-end Diffusion (SpeeDiff), a latent diffusion method that jointly trains the VAE and the diffusion model from scratch. In principle, joint training allows the diffusion loss gradient to directly guide the VAE encoder, encouraging the formation of a generation-friendly latent space and potentially yielding faster convergence than the conventional two-stage approach with a pretrained frozen VAE. However, a naive end-to-end implementation severely degrades performance, as unrestricted backpropagation of the diffusion loss leads to latent space collapse. Our main technical contribution is a simple yet effective Tweedie Pixel Reconstruction (TPR) loss, which provides additional pixel-level feedback by decoding a predicted clean latent from an intermediate noisy state using Tweedie's formula, thereby alleviating collapse. Furthermore, our method enables jointly scaling a fully transformer-based architecture and enhances representation alignment within the end-to-end framework. Our SpeeDiff-XL model achieves over 140x and 61x faster training compared to Vanilla SiT and REPA, respectively, while attaining an FID of 1.50 without guidance on ImageNet 256x256 generation. With a more efficient 32x compressed VAE, our model further reaches an FID of 1.53 without guidance on ImageNet 512x512 generation.
