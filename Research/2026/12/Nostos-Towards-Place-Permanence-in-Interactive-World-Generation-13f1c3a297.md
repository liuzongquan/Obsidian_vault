---
title: "Nostos: Towards Place Permanence in Interactive World Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04759"
tags: ["Nostos", "世界模型", "视图对齐记忆"]
---

# Nostos: Towards Place Permanence in Interactive World Generation

提出Nostos视图对齐投影记忆，仅增0.115%参数，使交互式视频世界重访背景PSNR从10.78提至16.46dB。

[阅读原文](https://arxiv.org/abs/2612.04759)

## 内容

arXiv:2612.04759v1 Announce Type: cross
Abstract: When a user explores an interactive video world and returns to an earlier viewpoint, the surrounding scene should still be there even as characters and vehicles move on. Current streaming world models lack this place permanence: even with a full lifelong key-value (KV) cache, past tokens remain in their original camera views, so the scene drifts upon return. We present Nostos, a view-aligned projective memory for streaming video diffusion transformers (DiTs) that adds only 0.115% trainable parameters without modifying the backbone or its KV cache. At each segment, Nostos retrieves recent and long-lag past views by 3D frustum overlap, warps them into the live camera in pixel space, and re-encodes them with causal reliability cues. Simply injecting warped views would drag moving subjects back to past poses. Instead, a reader trained on causal past prefixes uses a static-surface prior and Null-slotted cross-attention to reuse static structure and keep foreground actors coherent and moving. Conditioning only the high-noise denoising steps anchors coarse 3D layout, while unconditioned low-noise steps avoid blurring fine texture under monocular warp errors. Nostos raises revisit background PSNR over native Hy-Nomas from 10.78 to 16.46 dB on third-person game loops and 8.55 to 14.46 dB in CARLA, and lifts held-out first-person endpoint PSNR from 9.72 to 13.67 dB. Across these benchmarks, it also outperforms Matrix-Game 3.5, Memorizon, and SANA-WM in revisit fidelity, even when they receive the initial frame on text-only prompts, and generalizes to single-image-initialized worlds.
