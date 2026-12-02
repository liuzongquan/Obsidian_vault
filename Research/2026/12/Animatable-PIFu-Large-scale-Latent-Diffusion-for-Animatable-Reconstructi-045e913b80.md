---
title: "Animatable-PIFu: Large-scale Latent Diffusion for Animatable Reconstruction of Clothed Humans from a Single Image"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00627"
tags: ["潜扩散", "人体重建", "重定姿态"]
---

# Animatable-PIFu: Large-scale Latent Diffusion for Animatable Reconstruction of Clothed Humans from a Single Image

提出重定姿态潜扩散模型替代姿态变换函数，从单张非标准姿态图像重建可驱动的着装人体3D模型。

[阅读原文](https://arxiv.org/abs/2612.00627)

## 内容

arXiv:2612.00627v1 Announce Type: new
Abstract: In the field of animatable reconstruction of clothed humans from a single image, we seek to predict a 3D model (i.e. shape and geometry) of a clothed human subject that is in a standardized body pose, using only a single input image of that clothed human subject, who is not photographed in the standardized body pose in that input image. Existing methods tackle this task by relying on a transformation function that maps any arbitrary body pose to the standardized body pose. This function, however, is inherently only a rough estimation and often gives inaccurate results. With our Animatable-PIFu, we propose an entirely new approach that by-passes the need for the transformation function.
Animatable-PIFu offers a total of three new contributions. The first and primary contribution is the introduction of a re-posing latent diffusion model which, via prior knowledge extracted from billions of images, is capable of re-posing a human subject within a 2D image directly. Secondly, Animatable-PIFu proposes a novel transfer-learning-based mechanism that capitalizes on unconventional data to further enhance the re-posing latent diffusion model. Thirdly, we demonstrate an optional technique to finetune and re-purpose our re-posing latent diffusion model in order to generate UV texture maps for specific body parts. Our experiments show that Animatable-PIFu outperform current SOTA methods in animatable reconstruction of clothed humans from a single image.
