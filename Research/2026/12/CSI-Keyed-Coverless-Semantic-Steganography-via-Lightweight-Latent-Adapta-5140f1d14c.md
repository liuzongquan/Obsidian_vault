---
title: "CSI-Keyed Coverless Semantic Steganography via Lightweight Latent Adaptation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04437"
tags: ["语义隐写", "CSI密钥", "扩散生成"]
---

# CSI-Keyed Coverless Semantic Steganography via Lightweight Latent Adaptation

提出以信道状态信息为本地密钥的无载体语义隐写，合法重建比最强窃听者高约6dB，且无需分发密钥。

[阅读原文](https://arxiv.org/abs/2612.04437)

## 内容

arXiv:2612.04437v1 Announce Type: cross
Abstract: The prevalence of AI agents motivates wireless semantic communication that conceals sensitive observations while preserving reliable recovery. We propose a coverless semantic steganography framework that exploits reciprocal channel state information as a locally derived key, binding diffusion-based generation and recovery to the legitimate wireless link without distributing a separate steganographic key. High-level semantic adaptation through a lightweight CSI feature extractor and conditional normalizing flow, with the pretrained diffusion backbone frozen, supports privacy-aware communication among AI agents. Three fine-tuning objectives address denoising compatibility and reconstruction under semantic-channel noise, distinguishability between legitimate and wrong-key conditioning latents through bounded triplet separation, and compact information packing within designated semantic latent neighborhoods through Gaussian anchoring and volume regularization. Experiments on FFHQ and CelebA-HQ over QuaDRiGa-generated channels shows that legitimate reconstruction outperforms the best-informed eavesdropper by $6.20$ and $5.77$\,dB. At $8$ and $11$\,dB SNR, legitimate identity-match rates exceed twice this eavesdropper's across both datasets. Under time-division duplexing estimate mismatch, reconstruction on CelebA-HQ loses $0.40$\,dB PSNR at $10$\,dB data-channel SNR and a transmitter-CSI normalized mean-square error of $-10.46$\,dB, demonstrating robustness within the tested mismatch range.
