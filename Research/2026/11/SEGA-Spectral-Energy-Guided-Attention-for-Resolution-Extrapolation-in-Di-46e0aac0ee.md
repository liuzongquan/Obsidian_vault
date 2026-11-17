---
title: "SEGA: Spectral-Energy Guided Attention for Resolution Extrapolation in Diffusion Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.22668"
tags: ["SEGA", "DiT", "分辨率外推"]
---

# SEGA: Spectral-Energy Guided Attention for Resolution Extrapolation in Diffusion Transformers

提出免训练方法SEGA，按潜变量空间频谱结构在RoPE不同频段动态缩放注意力，改善扩散Transformer高分辨率生成。

[阅读原文](https://arxiv.org/abs/2605.22668)

## 内容

arXiv:2605.22668v2 Announce Type: replace
Abstract: Diffusion transformers (DiTs) have emerged as a dominant architecture for text-to-image generation, yet their performance drops when generating at resolutions beyond their training range. Existing training-free approaches mitigate this by modifying inference-time attention behavior, often through Rotary Position Embeddings (RoPE) extrapolation combined with attention scaling. However, these strategies apply a uniform and content-agnostic scaling across RoPE components with distinct frequency characteristics, inducing a trade-off between preserving global structure and recovering fine detail. We introduce SEGA, a training-free method that dynamically scales attention across RoPE components according to the latent's spatial-frequency structure at each denoising step. This adaptive scaling improves both structural coherence and fine-detail fidelity. Experiments show that SEGA consistently improves high-resolution synthesis across multiple target resolutions, outperforming state-of-the-art training-free baselines.
