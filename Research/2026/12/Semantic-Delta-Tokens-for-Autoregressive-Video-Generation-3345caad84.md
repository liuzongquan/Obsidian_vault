---
title: "Semantic Delta Tokens for Autoregressive Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40891"
tags: ["DeTAR", "语义增量Token", "视频生成"]
---

# Semantic Delta Tokens for Autoregressive Video Generation

提出语义增量token解耦运动与外观，32个token即可表达一帧变化，支持长视频生成。

[阅读原文](https://arxiv.org/abs/2611.40891)

## 内容

arXiv:2611.40891v2 Announce Type: replace
Abstract: Autoregressive (AR) generation is essential for long videos, as each segment builds on the last. AR diffusion models entangle motion with appearance and model physics poorly. Agents separate them only via slow tool calls. Prior decoupled designs train tokenizers for reconstruction and confine causality to short clips. We decouple motion from appearance with semantic delta tokens: an AR model predicts motion as tokens, which a diffusion model renders. Our tokens have three properties. (1) Semantic: predicting semantic feature evolution, not reconstructing appearance, makes them easier to learn. (2) Chunk-level: chunks are encoded independently, enabling chunk-wise causal generation of long videos. (3) Delta: encoding only inter-frame change, 32 tokens per chunk suffice, nearly 50x fewer than a 480p frame's roughly 1,500 SigLIP tokens. Built on these tokens, we present DeTAR, which pairs the renderer with a vision-language model reasoning natively from the first frame, optionally with video or text. Extensive experiments show that DeTAR captures physical dynamics, generates well beyond five-second training clips, transfers motion zero-shot, and enables fine-grained temporal control.
