---
title: "Fast and Strong Image Protection against Diffusion Personalization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22494"
tags: ["PDM", "图像保护", "扩散个性化"]
---

# Fast and Strong Image Protection against Diffusion Personalization

提出一次训练即可采样扰动的保护扩散模型，用目标残差投影损失后训练，性能超九个基线且成本仅1/10。

[阅读原文](https://arxiv.org/abs/2611.22494)

## 内容

arXiv:2611.22494v1 Announce Type: new
Abstract: Personalized text-to-image diffusion models can reproduce a person from a handful of photographs. Image protection perturbs each image before publication so that fine-tuning on it fails, but it optimizes every perturbation from scratch, so its cost grows with the number of images. We present the protective diffusion model (PDM), which is trained once and samples the perturbation of a new image over many denoising steps. PDM distills an iterative teacher and is then post-trained with the target residual projection (TRP) loss as a reward, a stronger objective than existing ones. PDM outperforms nine baselines on faces and artworks and nearly matches its teacher at a tenth of the cost.
