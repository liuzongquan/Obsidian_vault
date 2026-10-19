---
title: "Rethinking the design space of Vanilla Pixel Diffusion Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23854"
tags: ["MFlow", "像素扩散", "ConvRefiner"]
---

# Rethinking the design space of Vanilla Pixel Diffusion Transformers

提出自适应参数化MFlow在x0与速度预测间插值，并加ConvRefiner恢复高频统计，覆盖ImageNet、视频与文生图。

[阅读原文](https://arxiv.org/abs/2610.23854)

## 内容

arXiv:2610.23854v1 Announce Type: new
Abstract: Pixel-space diffusion models have recently re-emerged as a compelling alternative to latent diffusion, avoiding the lossy latent bottleneck and separately trained autoencoder. JiT shows that a vanilla diffusion transformer can generate directly in pixel space by replacing the commonly used velocity prediction ($\boldsymbol{u}$-prediction) with clean image prediction ($\boldsymbol{x\_0}$-prediction). In this work, we revisit this choice and introduce MFlow, an adaptive parameterization that learns to interpolate between $\boldsymbol{x\_0}$- and $\boldsymbol{u}$-prediction across principal directions of the data, learned end-to-end with diffusion training. We find that the preferred parameterization varies systematically with the data representation and model capacity -- notably, increasing model capacity shifts preference toward velocity prediction. We evaluate MFlow across ImageNet, UCF-101 video, and large-scale text-to-image generation, demonstrating competitive or improved generative performance across diverse settings. In addition, we find that vanilla pixel diffusion transformers, irrespective of parameterization, retain a persistent high-frequency deficit relative to real images. To address this, we introduce ConvRefiner, a lightweight convolutional module trained post-hoc with an adversarial loss while keeping the diffusion backbone frozen. With only a small amount of additional training, ConvRefiner restores the high-frequency statistics of generated images while preserving FID. Project webpage: https://soumik-kanad.github.io/mflow-diffusion/.
