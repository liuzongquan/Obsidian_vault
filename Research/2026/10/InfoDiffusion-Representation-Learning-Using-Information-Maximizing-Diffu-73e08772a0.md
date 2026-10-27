---
title: "InfoDiffusion: Representation Learning Using Information Maximizing Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2306.08757"
tags: ["InfoDiffusion", "表征学习", "互信息正则"]
---

# InfoDiffusion: Representation Learning Using Information Maximizing Diffusion Models

InfoDiffusion用观测与隐变量互信息正则扩散模型，学到可解释解耦表征并保持高采样质量。

[阅读原文](https://arxiv.org/abs/2306.08757)

## 内容

arXiv:2306.08757v2 Announce Type: replace-cross
Abstract: While diffusion models excel at generating high-quality samples, their latent variables typically lack semantic meaning and are not suitable for representation learning. Here, we propose InfoDiffusion, an algorithm that augments diffusion models with low-dimensional latent variables that capture high-level factors of variation in the data. InfoDiffusion relies on a learning objective regularized with the mutual information between observed and hidden variables, which is designed to improve latent space quality and to prevent the latents from being ignored by expressive diffusion-based decoders. Empirically, we find that InfoDiffusion learns disentangled and human-interpretable latent representations that are competitive with state-of-the-art generative and contrastive methods, while retaining the high sample quality of diffusion models. Our method enables manipulating the attributes of generated images and has the potential to assist tasks that require exploring a learned latent space to generate quality samples, e.g., generative design.
