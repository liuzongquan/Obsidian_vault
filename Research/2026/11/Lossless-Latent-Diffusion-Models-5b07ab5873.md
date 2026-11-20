---
title: "Lossless Latent Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25454"
tags: ["LLDM", "无损扩散", "潜空间变换"]
---

# Lossless Latent Diffusion Models

提出无损潜扩散模型LLDM，用残差潜变换与非均匀缩放实现像素级精确重建的图像生成。

[阅读原文](https://arxiv.org/abs/2611.25454)

## 内容

arXiv:2611.25454v1 Announce Type: new
Abstract: We study the problem of training image diffusion models while preserving pixel-exact reconstruction. Prior works typically address this problem by directly modeling images in pixel space, requiring modifications to the diffusion training objective or model architecture. In this work, we introduce a different paradigm: rather than modifying diffusion models, we construct a lossless transformation that maps pixels into a representation more amenable to diffusion modeling. We term our approach the Lossless Latent Diffusion Model (LLDM). We construct LLDM using residual latent transformation and uneven latent scaling, and explain its effectiveness through a proposed metric, semantic rank priority (SRP). Empirically, LLDM substantially outperforms prior pixel-space diffusion models in generation quality and even surpasses several widely used lossy VAEs. Furthermore, we show that SRP is strongly correlated with downstream generative performance.
