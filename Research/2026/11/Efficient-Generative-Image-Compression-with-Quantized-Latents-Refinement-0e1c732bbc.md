---
title: "Efficient Generative Image Compression with Quantized Latents Refinement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.29691"
tags: ["GR-GIC", "生成式压缩", "低延迟"]
---

# Efficient Generative Image Compression with Quantized Latents Refinement

提出GR-GIC，用熵上下文引导潜变量细化与重排残差量化，Kodak上较OneDC BD-rate最高省42%。

[阅读原文](https://arxiv.org/abs/2610.29691)

## 内容

arXiv:2610.29691v2 Announce Type: replace
Abstract: Generative image compression (GIC) delivers strong perceptual quality. However, GIC methods with strong perceptual quality often rely on pretrained diffusion models with high latency, while recent lightweight GIC methods reduce latency but compromise perceptual quality. At low bitrates, coarse deterministic quantization can map nearby encoder latents representing different fine details to the same quantized point, making those details difficult to recover. Motivated by this, we propose GR-GIC which delivers competitive compression performance with fast inference. For better performance, we introduce Guided Refinement (GR), which combines latent refinement guided by entropy context with adaptive perturbations, jointly improving reconstruction at low bitrates. For fast inference, we introduce reorganized projected residual vector quantization, which equivalently reorganizes residual updates into low-dimensional lookups to expose greater parallelism and reduce latency. Experiments on Kodak show that GR-GIC achieves BD-rate savings of 22.09%, 42.14%, 19.35%, and 30.87% over OneDC for LPIPS, DISTS, PSNR, and FID, respectively. Moreover, our CUDA implementation encodes and decodes in 2.81 and 3.48 ms on an NVIDIA A100, achieving $27.36\times$ and $58.77\times$ speedups over the official OneDC implementation, respectively. We further evaluate GR-GIC on an NVIDIA Jetson Orin NX, demonstrating competitive coding speed on edge hardware.
