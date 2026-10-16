---
title: "Semantic Latent Alignment for Flow Matching with Invertible Bi-Lipschitz Adapters"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21332"
tags: ["流匹配", "潜空间对齐", "双Lipschitz"]
---

# Semantic Latent Alignment for Flow Matching with Invertible Bi-Lipschitz Adapters

论文冻结编解码器，用可逆双Lipschitz适配器对齐语义潜空间，改善医学影像生成与编辑。

[阅读原文](https://arxiv.org/abs/2610.21332)

## 内容

arXiv:2610.21332v1 Announce Type: new
Abstract: Pretrained latent spaces trade compression, reconstruction, and the learnability of the coordinates a downstream generator has to work in, which complicates adapting these spaces to different domains or tasks: continued training is expensive, and without a new alignment objective it often fails to improve downstream generation. We instead leave the encoder and decoder fixed and change only the coordinates between them, using an invertible bi-Lipschitz adapter aligned offline to a semantic teacher and frozen during class-conditional flow matching. Invertibility preserves compatibility with the pretrained autoencoder, while the bi-Lipschitz constraint limits how far alignment can distort its latent geometry. This provides a simple way to improve semantic organization while retaining the compression and reconstruction properties of the original latent space. On two medical imaging datasets, constrained latent adaptation improves feature metrics, seed stability and counterfactual edit strength, while remaining competitive on downstream classification. In contrast, unconstrained adaptation can become highly anisotropic and sensitive despite remaining invertible, highlighting the importance of controlling geometric distortion. Our results suggest that carefully constrained post-hoc adaptation offers a parameter-efficient and tuning-free alternative to jointly modifying the representation during generative training.
