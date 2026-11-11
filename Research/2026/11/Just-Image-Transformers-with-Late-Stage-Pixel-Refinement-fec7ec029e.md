---
title: "Just Image Transformers with Late-Stage Pixel Refinement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13120"
tags: ["JiT", "像素精修", "FID 1.78"]
---

# Just Image Transformers with Late-Stage Pixel Refinement

在JiT无潜变量扩散Transformer后训练阶段加入卷积像素通路并仅在最后20%去噪激活，ImageNet256 FID降至1.78。

[阅读原文](https://arxiv.org/abs/2611.13120)

## 内容

arXiv:2611.13120v1 Announce Type: cross
Abstract: Recent work on latent-free diffusion transformers has demonstrated the feasibility of training image generators without a latent VAE. This avoids compression artifacts from the VAE and simplifies the training pipeline. In particular, JiT showed that even a standard transformer can be trained to generate images when the model is trained to predict the final image ($x$-prediction). Even though JiT unlocks training efficiency comparable to latent models, it still suffers from reduced image quality likely arising from modeling the image as a collection of large patches. In this work, we revisit JiT and show that adding simple convolutional pixel-pathway layers in a post-training phase significantly improves generation quality. Moreover, we show that the added pixel-pathway does not need to be active in the early denoising stages, and can be activated as late as in the last $20\%$ of the denoising process. Our experiments on ImageNet@256 show improvements compared to the original JiT results, achieving an FID of $1.78$ (from $2.34$ with corrected sampling), without using additional losses.
