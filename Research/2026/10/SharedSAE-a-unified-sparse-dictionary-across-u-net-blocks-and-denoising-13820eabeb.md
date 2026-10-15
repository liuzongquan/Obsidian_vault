---
title: "SharedSAE: a unified sparse dictionary across u-net blocks and denoising time for diffusion models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13997"
tags: ["SharedSAE", "稀疏自编码器", "SDXL"]
---

# SharedSAE: a unified sparse dictionary across u-net blocks and denoising time for diffusion models

提出SharedSAE，在SDXL 1.0的四个U-Net块与全部50个去噪步间共享单一稀疏字典，可将I2P检测阳性生成从139降至1并追踪概念表征跨块迁移。

[阅读原文](https://arxiv.org/abs/2610.13997)

## 内容

arXiv:2610.13997v1 Announce Type: cross
Abstract: Concept representations in diffusion models drift across network depth and denoising time, yet existing sparse autoencoders offer only per-block or per-timestep dictionaries, leaving no single feature dictionary for localization and intervention in the network. We present Shared Sparse Autoencoder (SharedSAE), which learns one sparse dictionary shared across four U-Net attention blocks and all 50 denoising steps of SDXL 1.0. A block-specific low-rank input adapter aligns the residual distribution of each block before the shared encoder, and a temporal conditioning module with a shared timestep branch and a block-timestep correction branch absorbs temporal non-stationarity. Despite spanning both axes, Shared SAE preserves a coherent dictionary structure. Built on the shared dictionary, localized feature suppression reduces the number of NudeNet-positive generations in the I2P detector-positive subset from 139 to 1. Tracing sparse features across the trajectory further reveals that concept representations are redistributed across U-Net blocks during generation, shifting from the earliest downsampling block toward intermediate and later blocks as denoising proceeds. SharedSAE thus provides a unified, interpretable, and intervention-ready representation space for diffusion models, enabling concept analysis and erasure at any covered block and denoising step.
