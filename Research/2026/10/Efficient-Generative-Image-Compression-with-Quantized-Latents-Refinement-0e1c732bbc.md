---
title: "Efficient Generative Image Compression with Quantized Latents Refinement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29691"
tags: ["GR-GIC", "生成式压缩", "P-RVQ"]
---

# Efficient Generative Image Compression with Quantized Latents Refinement

提出轻量生成式图像压缩GR-GIC，结合熵上下文引导潜在精修与重排投影残差量化，A100上编解码约4.6/6.0毫秒。

[阅读原文](https://arxiv.org/abs/2610.29691)

## 内容

arXiv:2610.29691v1 Announce Type: new
Abstract: Generative image compression (GIC) delivers strong perceptual quality at low bitrates. However, GIC methods with strong perceptual quality often rely on pretrained diffusion models with high latency, while recent lightweight GIC methods reduce latency but deliver lower perceptual quality. We observe that, for lightweight GIC methods at low bitrates, coarse deterministic quantization can collapse nearby encoder latents corresponding to different fine details to the same point, making these details difficult to recover. Motivated by this, we propose GR-GIC, an efficient GIC that delivers competitive reconstruction performance with fast inference. For better performance, we introduce Guided Refinement (GR), which combines latent refinement guided by entropy context with adaptive perturbations for training regularization, jointly improving reconstruction at low bitrates. For fast inference, we introduce reorganized projected residual vector quantization (P-RVQ), which equivalently reorganizes residual updates into low-dimensional lookups to expose greater parallelism and reduce sequential computation. Experiments on Kodak show that for performance, compared with OneDC, GR-GIC achieves BD-rate savings of 23.19%, 37.71%, 22.30%, and 22.14% for LPIPS, DISTS, PSNR, and FID, respectively. For fast inference, the highly optimized implementation of GR-GIC encodes and decodes in 4.60 and 5.98 ms on an NVIDIA A100. Specifically, the reorganized P-RVQ implementation achieves a $3.14\times$ average speedup over the original implementation under the same FP32 setting. On an NVIDIA Jetson Orin NX, GR-GIC achieves latency comparable to lightweight GIC methods.
