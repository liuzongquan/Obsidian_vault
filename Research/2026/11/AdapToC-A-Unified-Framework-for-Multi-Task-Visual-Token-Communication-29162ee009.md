---
title: "AdapToC: A Unified Framework for Multi-Task Visual Token Communication"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28775"
tags: ["AdapToC", "视觉token传输", "软比特后验"]
---

# AdapToC: A Unified Framework for Multi-Task Visual Token Communication

提出单次前向的视觉token无线传输框架AdapToC，用软比特后验打破UEP二值化，Rayleigh LPIPS从0.6551降至0.3312。

[阅读原文](https://arxiv.org/abs/2611.28775)

## 内容

arXiv:2611.28775v1 Announce Type: new
Abstract: Pretrained discrete visual tokenizers supply compact latents for synthesis, recognition, and embodied perception, yet wireless token streaming remains fragile. Under fading and noisy pilots, hard cyclic redundancy check (CRC) erasures turn corrupted blocks into missing tokens while frozen decoders amplify edge errors, which can collapse unequal error protection (UEP) into a binary choice between strong coding and omission under severe fading. Soft bit posteriors break this collapse. We present AdapToC, a single-pass transceiver that restores multi-tier rate-distortion tradeoffs without altering tokenizer weights or differentiating through pixel decoders. We align codebook geometry to the channel via offline frequency-weighted Pseudo-Gray relabeling and Halton dispersion to contract bit and burst errors with zero overhead. Because soft recovery pulls intermediate rates onto the three-tier convex hull, our unit-gated AdaLN sender schedules protection tiers across channel budgets, while our pilot-calibrated receiver feeds factorized codebook posteriors into a ConvNeXt-attention restorer with CRC bypass. We co-train AdapToC solely in latent space via counterfactual utility estimation and codebook cross-entropy regularization. On identical VQGAN-f16 tokens, AdapToC outperforms TONIC and adaptive TokenCom+AMC, cuts multi-SNR Rayleigh LPIPS from 0.6551 to 0.3312 within the frozen-tokenizer PSNR ceiling, and saves 43.8% Rician-K6 symbols at matched quality. Our single-pass restorer runs 8.3x faster than iterative resampling, raises accuracy while accelerating decoder-free recognition 20.6x, and improves fidelity plug-and-play across TiTok, VAR, and zero-shot NuPlan.
