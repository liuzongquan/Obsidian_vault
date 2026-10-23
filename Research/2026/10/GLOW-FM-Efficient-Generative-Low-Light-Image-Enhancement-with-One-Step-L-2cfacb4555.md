---
title: "GLOW-FM: Efficient Generative Low-Light Image Enhancement with One-Step Latent Flow Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31222"
tags: ["GLOW-FM", "低光增强", "流匹配"]
---

# GLOW-FM: Efficient Generative Low-Light Image Enhancement with One-Step Latent Flow Matching

用冻结Tiny-VAE潜空间的一步流匹配实现低光增强，小模型仅需34 GFLOPs。

[阅读原文](https://arxiv.org/abs/2610.31222)

## 内容

arXiv:2610.31222v1 Announce Type: new
Abstract: Low-light image enhancement (LLIE) aims to recover well-exposed and perceptually faithful images from severely degraded observations. Recent diffusion-based generative methods achieve strong perceptual quality by leveraging powerful image priors, but their iterative sampling incurs substantial computational cost, limiting practical deployment. Despite recent efficiency gains in generative LLIE, high-quality enhancement with a single function evaluation and low overall computation remains challenging, particularly under diverse real-world low-light conditions. We introduce GLOW-FM, a one-step latent flow-matching framework for efficient generative LLIE. GLOW-FM performs conditional transport in the latent space of a frozen Tiny-VAE and leverages Terminal Velocity Matching (TVM) to enable enhancement with a single function evaluation. Matched comparisons with alternative one-step objectives support TVM as an effective design choice, and, to the best of our knowledge, this is its first adaptation to image restoration and specifically to LLIE. Extensive experiments on challenging real-world benchmarks demonstrate that GLOW-FM achieves competitive image quality and state-of-the-art cross-dataset generalization while requiring only a single function evaluation and 34 GFLOPs for the small variant. These findings highlight the potential of GLOW-FM to bring generative LLIE closer to practical deployment through single-step inference and compact latent modeling. Code will be made publicly available upon publication.
