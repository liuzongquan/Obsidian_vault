---
title: "Ultra Flash: Scaling Real-Time Streaming Video Generation to High Resolutions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.09150"
tags: ["Ultra Flash", "实时视频生成", "1K分辨率"]
---

# Ultra Flash: Scaling Real-Time Streaming Video Generation to High Resolutions

提出级联流式框架Ultra Flash，单GPU实现1K约30FPS、2K约18FPS的实时高分辨率视频生成。

[阅读原文](https://arxiv.org/abs/2606.09150)

## 内容

arXiv:2606.09150v4 Announce Type: replace
Abstract: While recent autoregressive video diffusion models achieve remarkable streaming quality, they remain confined to low resolutions (e.g., 480P), leaving efficient, scalable, real-time high-resolution video generation a fundamental open challenge. To bridge this gap, we present Ultra Flash, a cascaded streaming framework capable of real-time high-resolution video generation. Ultra Flash achieves ~30 FPS at 1K resolution and ~18 FPS at 2K resolution on a single GPU through three key contributions: (1) an architecture-preserving T2V-to-TV2V super-resolution training paradigm coupled with an AIGC-oriented data degradation pipeline that effectively preserves the generative capability of the base model, enabling enhanced high-resolution detail when cascaded after mainstream low-resolution generative models; (2) a causal streaming latent upsampler paired with a high-resolution decoder, which enhances spatiotemporal coherence while enabling efficient latent spatial scaling and precise high-resolution decoding with negligible computational overhead; and (3) a cascade high-resolution streaming video generation optimization scheme that first performs hybrid-reward-enhanced sparse causalization and single-step distillation of the super-resolution model, then introduces cascaded streaming self-forcing preference optimization with dynamic cache management, jointly enhancing overall coherence, improving quality, and enabling real-time high-resolution streaming video generation. Extensive experiments demonstrate that Ultra Flash reliably produces ultra-high-resolution streaming video while maintaining state-of-the-art visual quality and superior efficiency. Project Page: https://xin1u.github.io/UltraFlash/
