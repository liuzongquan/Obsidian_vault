---
title: "Asymmetric Flow Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 86
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.12964"
tags: ["AsymFlow", "像素生成", "流模型"]
---

# Asymmetric Flow Models

提出AsymFlow非对称秩速度参数化，ImageNet 256像素生成FID达1.57，并可微调潜流模型转像素模型。

[阅读原文](https://arxiv.org/abs/2605.12964)

## 内容

arXiv:2605.12964v3 Announce Type: replace
Abstract: Flow-based generation in high-dimensional pixel spaces is difficult because velocity prediction requires modeling high-dimensional noise, even when data has strong low-rank structure. We present Asymmetric Flow Modeling (AsymFlow), a rank-asymmetric velocity parameterization that restricts noise prediction to a low-rank subspace while keeping data prediction full-dimensional. From this asymmetric prediction, AsymFlow analytically recovers the full-dimensional velocity, leaving the network architecture and the standard flow-matching training and sampling procedures unchanged. On ImageNet 256$\times$256, AsymFlow achieves a leading 1.57 FID, outperforming prior DiT/JiT-like pixel diffusion models by a large margin. AsymFlow also provides the first-ever route for finetuning pretrained latent flow models into pixel-space models: aligning the low-rank pixel subspace to the latent space gives a seamless initialization that preserves the latent model's high-level semantics and structure, so finetuning mainly improves low-level mismatches rather than relearning pixel generation. We show that the pixel AsymFlow model finetuned from FLUX.2 klein 9B establishes a new state of the art for pixel-space text-to-image generation, beating its latent base on HPSv3, DPG-Bench, and GenEval while qualitatively showing substantially improved visual realism.
