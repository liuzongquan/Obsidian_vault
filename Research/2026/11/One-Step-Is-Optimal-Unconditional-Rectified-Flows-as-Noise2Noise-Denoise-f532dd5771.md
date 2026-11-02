---
title: "One Step Is Optimal: Unconditional Rectified Flows as Noise2Noise Denoisers for Low-Dose CT"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.31670"
tags: ["RF去噪", "Noise2Noise", "低剂量CT"]
---

# One Step Is Optimal: Unconditional Rectified Flows as Noise2Noise Denoisers for Low-Dose CT

研究无干净标签的rectified flow去噪，证明一步速度场即MMSE去噪器，并在低剂量CT验证多步反而降PSNR。

[阅读原文](https://arxiv.org/abs/2609.31670)

## 内容

arXiv:2609.31670v2 Announce Type: replace
Abstract: We study rectified flows for denoising without clean training targets. For an unconditional rectified flow trained on Noise2Noise pairs, the optimal velocity field yields the minimum mean squared error (MMSE) denoiser in one step. In a jointly Gaussian model, we show that integrating the flow before applying its denoising readout increases error with integration time. The flow transports between noisy distributions, so its endpoint is not a clean-image estimate. Experiments on low-dose CT and Gaussian-corrupted natural images follow this pattern: one-step flow performs similarly to direct regression on the same pairs, whereas additional Euler steps reduce PSNR. A direct regressor using spatially separated, similar patches gives our best label-free CT result, a $1.99$\,dB gain over the noisy input. We report these results in CTDenoiser, a benchmark covering five architectures, supervised and self-supervised training, and two per-image methods. Supervised CNNs gain about $4$\,dB, while label-free performance depends strongly on how training pairs account for correlated CT noise. A channelized Hotelling observer also shows that fidelity gains need not improve lesion detectability: detectability falls at $160$\,HU despite higher PSNR and SSIM, while changes at $40$--$80$\,HU are small. Code, model definitions, and data-loading utilities will be released publicly; the repository link is withheld for anonymous review.
