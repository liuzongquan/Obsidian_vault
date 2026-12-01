---
title: "Representation-Augmented Diffusions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38485"
tags: ["RAD", "扩散模型", "表征对齐"]
---

# Representation-Augmented Diffusions

RAD把语义表征作潜变量并回喂去噪器，ImageNet 256上以70倍更少训练迭代匹配SiT的FID，代码已开源。

[阅读原文](https://arxiv.org/abs/2611.38485)

## 内容

arXiv:2611.38485v1 Announce Type: cross
Abstract: Diffusion models achieve state-of-the-art sample quality but lack an inherent mechanism to learn explicit semantic representations of the data. We propose Representation-Augmented Diffusions (RAD), a new class of diffusion models that augments the denoising process with semantic representations as latent variables. We derive a variational lower bound for this model that recovers existing representation alignment methods as special cases and motivates a practical training objective. Our framework reveals a simple design choice that existing representation alignment methods leave unused: feeding the aligned representation back into the denoiser. This idea leads to order-of-magnitude reductions in the training iterations and sampling steps needed to reach a given sample quality, along with improved data efficiency, over standard diffusion. For instance, on class-conditional ImageNet 256x256 without classifier-free guidance, RAD matches the FID of SiT (trained for 7M iterations) with 70x fewer training iterations while preserving discriminative properties, demonstrating that strong representations can be learned without compromising sample quality. Across model scales, RAD outperforms or performs comparably to state-of-the-art representation alignment methods. RAD is also particularly effective with few sampling steps, and transfers to text-conditioned image generation. Overall, RAD is a strong alternative for efficient diffusion model training. Our code and models are available at https://github.com/mandt-lab/RAD
