---
title: "REPR: Representation Reconstruction for End-to-End Tuning with Latent Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05496"
tags: ["REPR", "潜扩散", "表征重建"]
---

# REPR: Representation Reconstruction for End-to-End Tuning with Latent Diffusion Models

提出REPR将预训练语义监督扩展到整个潜扩散流程，ImageNet 256 gFID 2.76，训练加速80倍。

[阅读原文](https://arxiv.org/abs/2612.05496)

## 内容

arXiv:2612.05496v1 Announce Type: new
Abstract: Representation alignment has emerged as an effective approach for end-to-end training of latent diffusion models. However, semantic supervision from pretrained visual representations in existing end-to-end methods is confined to specific components of latent diffusion models. In this paper, we introduce REPresentation Reconstruction (REPR), a new framework for end-to-end training that extends pretrained semantic supervision throughout the entire latent diffusion pipeline. REPR augments input images with learnable tokens and jointly encodes them using an VAE. The VAE is trained to reconstruct not only the image but also its pretrained visual representations, encouraging the latent space to retain semantic information alongside visual details. During denoising, REPR further aligns features of the clean latent estimated from the predicted velocity with the pretrained visual representations. These objectives together promote semantic consistency across autoencoding and denoising. On ImageNet at 256$\times$256 resolution, REPR achieves a gFID of 2.76 without classifier-free guidance after only 80 end-to-end training epochs. Moreover, REPR demonstrates remarkable convergence acceleration, achieving 80$\times$ and 35$\times$ faster training than SiT and REPA, respectively.
