---
title: "SPACE-SET: Staged Pixel-Space Adaptation of Conditioning and EO Generation for Low-Step SAR-to-EO Translation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38782"
tags: ["SPACE-SET", "SAR转光学", "像素空间"]
---

# SPACE-SET: Staged Pixel-Space Adaptation of Conditioning and EO Generation for Low-Step SAR-to-EO Translation

分阶段把预训练潜空间生成器改造成无VAE像素空间模型，一步生成推理比SOTA基线快约76倍。

[阅读原文](https://arxiv.org/abs/2611.38782)

## 内容

arXiv:2611.38782v1 Announce Type: new
Abstract: Latent generative models have shown promise in SAR-to-Electro-Optical Translation (SET), but their reliance on variational autoencoders (VAEs) can limit fine-grained fidelity and low-step inference efficiency. Recent advances in pixel-space diffusion, particularly direct clean-image prediction from noisy pixels, have renewed interest in VAE-free generation and motivated adapting pretrained latent generators. We introduce SPACE-SET (Staged Pixel-Space Adaptation of Conditioning and EO Generation for SAR-to-EO Translation), a staged framework that converts a pretrained latent generator into a VAE-free pixel-space model. To avoid disrupting pretrained representations through simultaneous modality conversion, EO Pixel Transfer (EPT) first adapts the EO generation pathway to pixel space while preserving the pretrained SAR conditioning pathway. SAR Pixel Adaptation (SPA) then converts the SAR conditioning pathway and jointly adapts the generator using pixel-wise uncertainty flow matching (PUFM) and Context-Preserving Distillation (CPD) from the EPT teacher. Both phases share a three-stage curriculum progressing from flow learning and representation alignment to perceptual and adversarial supervision. Low-Step Flow Adaptation (LFA) then separately fine-tunes one- and two-step generators from the SPA model under teacher guidance. Extensive experiments show that our two-step generator leads on four of five quality metrics on QXS-SAROPT, while our one-step generator maintains competitive translation quality with 76.07 times faster inference than a state-of-the-art SET baseline.
