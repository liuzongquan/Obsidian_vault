---
title: "Efficient Generative Video Compression with Causal Latent Modeling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05520"
tags: ["CGVC", "视频压缩", "因果潜建模"]
---

# Efficient Generative Video Compression with Causal Latent Modeling

提出因果生成视频压缩CGVC，UVG上DISTS BD-Rate较DCVC-RT降91.8%，720p解码39.2 FPS。

[阅读原文](https://arxiv.org/abs/2612.05520)

## 内容

arXiv:2612.05520v1 Announce Type: new
Abstract: Generative video codecs can synthesize realistic textures at ultra-low bitrates where conventional codecs exhibit severe perceptual degradation. However, the pursuit of increasingly powerful generative priors has resulted in systems that are computationally expensive, temporally unstable, and challenging to train and deploy. We present CGVC, a Causal Generative Video Compression framework designed for practical efficiency. We observe that tokenizer design plays a more important role in reconstruction quality than is commonly recognized. Motivated by this observation, CGVC is built upon an efficient causal video tokenizer with an enlarged information bottleneck. Temporal continuity across sequentially processed groups is maintained through causal latent coding, which propagates temporal context using a lightweight cache mechanism. In addition, a unified coding framework handles both I- and P-groups within a single model, substantially simplifying the overall system design. On UVG, CGVC achieves a 91.8% DISTS BD-Rate reduction over DCVC-RT and decodes 720p videos at 39.2 FPS (5.9$\times$ faster than GLC-Video) on a consumer GPU with 79.8% fewer computations.
