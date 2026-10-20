---
title: "Memory Forcing: Attendable Mid-Horizon History for Streaming Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11756"
tags: ["Memory Forcing", "流式视频生成", "KV缓存"]
---

# Memory Forcing: Attendable Mid-Horizon History for Streaming Video Generation

提出Memory Forcing，用归档/工作双bank与Bank-aware RoPE在固定缓存下保留中段历史，缓解流式视频生成的mid-horizon遗忘。

[阅读原文](https://arxiv.org/abs/2610.11756)

## 内容

arXiv:2610.11756v3 Announce Type: replace
Abstract: Autoregressive video diffusion enables causal video streaming without a bidirectional pass over the full clip, but existing few-step systems usually retain only the opening and most recent frames in a fixed-size KV cache. Once an event leaves this window, later frames can no longer attend to it, a failure we term mid-horizon forgetting. We present Memory Forcing, a few-step streaming method that preserves this missing history without increasing the cache size. Its Archive \& Working Banks partition the cache into sink, archive, and working regions, retaining diverse intermediate events alongside recent motion under fixed memory. Because absolute temporal indices drift outside the training range, Bank-aware RoPE reassigns indices at attention time so each bank remains distinguishable. At 1.3B, Memory Forcing leads on longer clips, shows the smallest drop from 5s to 60s among methods reporting all four lengths, and preserves subjects and scenes through leave-and-return. The same design scales to Wan2.2 5B, producing more physically plausible, realistic, and dynamic videos and, to our knowledge, the first public 5B model on this forcing line.
