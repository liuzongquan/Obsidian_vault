---
title: "SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 86
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37711"
tags: ["SANA-Video 2.5", "音频视频生成", "混合线性注意力"]
---

# SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation

提出SANA-Video 2.5，16B混合线性注意力模型在单GPU秒级生成带同步声音的768p视频。

[阅读原文](https://arxiv.org/abs/2611.37711)

## 内容

arXiv:2611.37711v1 Announce Type: new
Abstract: We introduce SANA-Video 2.5, a 16B model that generates 5-15 s 768p videos with synchronised sound in seconds on a single GPU. Linear attention keeps a fixed-size state at any length, suiting long-horizon generation. SANA-Video 2.5 scales the hybrid linear-attention backbone of SANA-Video 2.0 to 16B parameters and 15 s clips with sound. Core designs include: (1) Parallel audio stream: a 2B audio stream exchanges information with every layer of a 14B hybrid video model through time-aligned cross-attention. (2) Staged pre-training: audio is bootstrapped beside the frozen, LoRA-adapted video weights, then all 16B parameters train jointly. (3) Cross-latent few-step distillation: 4- and 8-step students learn from the stronger 33B MiniMax-H3 in its own latent space, and a Gauss-Newton pullback through a learned adapter raises the realised cosine of the teacher's update from 0.33 to 0.88. On one GB200, the 4-step student generates a 5 s 768p clip with audio in 2.9 s, about 45x faster than the 50-step teacher and 6-7x faster than few-step H3 models, yet scores higher than both on HPSv3. The 8-step student generates a 15 s clip in 14.7 s, faster than 8-step LTX-2.5 distilled (20.8 s), and in 9.0 s with Sol-Engine, MXFP8 and a tiny VAE decoder. Fine-tuned with read-only reference banks, the model further generates video and sound from multiple reference images, clips and sounds, following H3, with each asset bound to a subject in the prompt.
