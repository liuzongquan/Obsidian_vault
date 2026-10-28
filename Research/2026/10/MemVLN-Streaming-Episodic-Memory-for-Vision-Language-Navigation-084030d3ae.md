---
title: "MemVLN: Streaming Episodic Memory for Vision-Language Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35066"
tags: ["MemVLN", "视觉语言导航", "情景记忆"]
---

# MemVLN: Streaming Episodic Memory for Vision-Language Navigation

提出流式情景记忆框架MemVLN，在VLN-CE多数指标达SOTA，实机留出集成功率由17%升至47%。

[阅读原文](https://arxiv.org/abs/2610.35066)

## 内容

arXiv:2610.35066v2 Announce Type: replace
Abstract: Vision-language navigation (VLN) requires an embodied agent to follow language instructions through 3D environments. Maintaining persistent episodic memory remains a challenge for VLM-based streaming agents in long-horizon navigation. We present MEMVLN, a streaming episodic memory framework that maintains a bounded bank of compressed perceptual features annotated with timesteps and action-derived relative poses, and produces compact memory tokens via cross-attention. We pair the proposed memory with a frozen pretrained geometry encoder. To learn the memory module, we design a masking-based trajectory summarization task with multi-granularity sub-trajectory decomposition, encouraging route reconstruction exclusively from episodic memory. Under navigation training restricted to the official R2R/RxR trajectories, MEMVLN achieves state-of-the-art performance on most reported metrics on standard VLN-CE benchmarks. Long-horizon analyses further characterize when episodic memory is useful. For physical evaluation, we collect 30 instruction-conditioned episodes in one physical scene, use 24 as demonstrations for post-training, and hold out six for testing. On the held-out episodes, MEMVLN improves success over the VLM baseline from 17% to 40%, and post-training further raises it to 47%.
