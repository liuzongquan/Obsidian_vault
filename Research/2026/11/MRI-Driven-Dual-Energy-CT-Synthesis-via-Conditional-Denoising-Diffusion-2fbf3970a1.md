---
title: "MRI-Driven Dual-Energy CT Synthesis via Conditional Denoising Diffusion Probabilistic Models for MRI-only Radiotherapy and Protontherapy"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28294"
tags: ["DECT合成", "DDPM", "质子治疗"]
---

# MRI-Driven Dual-Energy CT Synthesis via Conditional Denoising Diffusion Probabilistic Models for MRI-only Radiotherapy and Protontherapy

用条件扩散模型从单次MRI合成双能CT，为MRI-only放疗与质子治疗提供组织信息。

[阅读原文](https://arxiv.org/abs/2611.28294)

## 内容

arXiv:2611.28294v1 Announce Type: cross
Abstract: Magnetic resonance imaging (MRI) provides excellent soft-tissue contrast without ionizing radiation but lacks the electron-density information needed for radiotherapy dose calculation. Dual-energy computed tomography (DECT) improves tissue characterization and stopping-power ratio (SPR) estimation for proton therapy, but requires additional radiation exposure. We developed a denoising diffusion probabilistic model (DDPM) to synthesize high- and low-energy CT (sHECT and sLECT) simultaneously from a single MRI scan. Retrospective paired MRI-DECT data from patients receiving head-and-neck proton therapy were used to train and evaluate a multi-decoder DDPM with SwinViT or ResUNet denoisers. Performance was compared with Pix2PixGAN and CycleGAN using image-quality metrics, Hounsfield unit (HU) errors, anatomical profiles, and SPR maps and uncertainties. The DDPM outperformed both generative adversarial network baselines in visual fidelity and quantitative image quality. For sHECT and sLECT, respectively, mean absolute errors were 36.29 +/- 5.25 and 43.72 +/- 6.77 HU; peak signal-to-noise ratios were 27.44 +/- 1.06 and 26.26 +/- 0.98 dB; structural similarity indices were 0.89 +/- 0.02 and 0.87 +/- 0.03; and normalized cross-correlations were 0.95 +/- 0.01 and 0.94 +/- 0.01. The synthesized images preserved anatomical boundaries, while uncertainties in derived SPR maps remained within the expected acceptable range. MRI-based DECT synthesis using DDPM may provide tissue-specific information for proton therapy planning while reducing the need for radiation-based DECT acquisition.
