---
title: "Decoding Without a Decoder: Direct Pixel Prediction from Diffusion Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22287"
tags: ["DWD", "扩散模型", "像素预测"]
---

# Decoding Without a Decoder: Direct Pixel Prediction from Diffusion Transformers

论文提出DWD让扩散Transformer末步直接预测像素，去掉解码器并使ImageNet FID从1.55降至1.43。

[阅读原文](https://arxiv.org/abs/2611.22287)

## 内容

arXiv:2611.22287v2 Announce Type: replace
Abstract: Latent diffusion models rely on a decoder to map denoised latents to pixels, adding complexity and inference cost. We introduce Decoding Without a Decoder (DWD), which lets a finetuned diffusion transformer produce final pixels directly through a linear head. Unlike previous methods, where the denoising output leads to final pixels, DWD separates the two roles: the original denoising head continues to drive sampling, then the new DWD head predicts the pixels at the final step. We extend pretrained latent models with DWD efficiently by finetuning only the last few transformer blocks, training the DWD head with pixel quality losses while anchoring the denoising head to the pretrained model to preserve the sample trajectory. Across latent image and video generators, DWD removes the decoder while maintaining or even improving pixel quality. On Wan video generation, it visibly reduces detail distortion and flickering, lowering warping error by 23%. Remarkably, the same separation also improves pixel diffusion models that do not even use a decoder: a final-step DWD head produces substantially better texture detail in text-to-image generation, and improves ImageNet FID from 1.55 to 1.43, a new state of the art among pixel flow models.
