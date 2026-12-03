---
title: "SparkStreamer: A unified acceleration framework for streaming audio-visual generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04263"
tags: ["SparkStreamer", "流式音视频生成", "MiniMax-H3"]
---

# SparkStreamer: A unified acceleration framework for streaming audio-visual generation

SparkStreamer把33B MiniMax-H3改为流式分块生成，4卡H200比原生快22倍，单张5090可在29.1GiB内运行。

[阅读原文](https://arxiv.org/abs/2612.04263)

## 内容

arXiv:2612.04263v1 Announce Type: new
Abstract: MiniMax-H3, a 33B diffusion model, generates video with stereo sound at a quality smaller models cannot match, but it renders whole clips offline, and its weights do not fit on a consumer card. SparkStreamer is a unified acceleration framework for streaming audio-visual generation: it turns the frozen H3 into a model that generates video and stereo sound chunk by chunk (0.7 s of 24 fps video per 5-latent chunk, 4 denoising steps), from text, a first frame and a camera trajectory, for 20 s video generation. Sparse attention and MXFP8 quantization enter the pipeline as training stages, each placed where streaming makes it learnable, so the released model is the accelerated model. A 20 s rollout generates 22.0x faster than native H3 on four H200 GPUs (33.0 s DiT, 14.6 fps); on four consumer RTX 5090 GPUs without NVLink, a 20 s rollout of the Stage-5 model finishes end to end in 96.62 s (23.3x faster than 50-step native H3 at 2,250 s) with constant per-chunk latency, and a single RTX 5090 runs this full 33B audio-visual model, finishing a 6.6 s request in 126.7 s within 29.1 GiB.
