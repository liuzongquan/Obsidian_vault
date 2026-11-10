---
title: "How to Train Your Latent Diffusion Language Model Jointly With the Latent Space"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 86
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.07933"
tags: ["LDLM", "潜空间扩散", "文本生成"]
---

# How to Train Your Latent Diffusion Language Model Jointly With the Latent Space

提出联合训练潜编码器、扩散模型与解码器的LDLM及训练配方，在OpenWebText和LM1B上生成质量更优且快2-13倍。

[阅读原文](https://arxiv.org/abs/2605.07933)

## 内容

arXiv:2605.07933v2 Announce Type: replace
Abstract: Latent diffusion models offer an attractive alternative to discrete diffusion for non-autoregressive text generation by operating on continuous text representations and denoising entire sequences in parallel. The major challenge in latent diffusion modeling is constructing a suitable latent space. In this work, we present the Latent Diffusion Language Model (LDLM), in which the latent encoder, diffusion model, and decoder are trained jointly. LDLM builds its latent space by reshaping the representations of a pre-trained language model with a trainable encoder, yielding latents that are easy to both denoise and decode into tokens. We show that naive joint training produces a low-quality diffusion model, and propose a simple training recipe consisting of an MSE decoder loss, diffusion-to-encoder warmup, adaptive timestep sampling, and decoder-input noise. Ablations show that each component substantially impacts generation performance. On OpenWebText and LM1B, LDLM achieves better generation performance than existing discrete and continuous diffusion language models while being $2{\text -}13\times$ faster, indicating that jointly learning the latent space is a key step toward making latent diffusion competitive for text generation.
