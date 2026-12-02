---
title: "GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02454"
tags: ["GaussianDiT", "3D高斯", "隐扩散"]
---

# GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion

提出GaussianDiT隐扩散框架生成室内3D高斯场景，几何覆盖从40.6%升至64.1%，采样速度比GaussianGPT快458倍。

[阅读原文](https://arxiv.org/abs/2612.02454)

## 内容

arXiv:2612.02454v1 Announce Type: new
Abstract: Structured latent diffusion can now generate high fidelity single 3D object Gaussians, while practical scene-level counterparts remain limited in scope and fidelity. We present GaussianDiT, a framework for fast generation of indoor 3D Gaussian scenes via diffusion. We first learn a compact and structured full scene Gaussian encoder by leveraging a pretrained 3DGS foundation model in our generative architecture. We thus construct the GaussianVAE with a hierarchical adaptive decoder that can produce varying number of Gaussian primitives in hierarchically decoded cells. Consequently, the number of latents remains limited, and generation becomes tractable with a single flow transformer. Despite this simple design, we enable several generative applications with improved performance and a large speedup. On a corpus of more than 7,000 indoor scenes, GaussianDiT improves geometric coverage from 40.6% to 64.1% over the autoregressive baseline and yields better completions. Compared to the state-of-the-art GaussianGPT, sampling a scene takes roughly two seconds, which is 458x faster.
