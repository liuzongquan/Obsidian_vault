---
title: "SoL-Refiner: Speed-of-Light One-Step Refinement for High-Resolution Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.37969"
tags: ["SoL-Refiner", "一步精修", "4K视频"]
---

# SoL-Refiner: Speed-of-Light One-Step Refinement for High-Resolution Video

提出单步视频精修SoL-Refiner，2K下优于外部精修器，精修延迟加速8.91倍。

[阅读原文](https://arxiv.org/abs/2609.37969)

## 内容

arXiv:2609.37969v2 Announce Type: replace
Abstract: High-resolution video generation is expensive, as its cost grows rapidly with the number of spatiotemporal tokens. A practical alternative first generates a lower-resolution video and then applies a refiner, but conventional multi-step refinement introduces a second sampling bottleneck. We present SoL-Refiner, a one-step video refiner that transforms low-resolution model outputs into 4K videos with a single denoising step. Our three-stage recipe combines high-resolution continual training, reinforcement learning (RL) post-training, and a final one-step distillation. We introduce Refiner-Bench, a video refinement benchmark constructed from the outputs of different video generators, and use a shared-input protocol to compare refiners at approximately 2K output resolution. With LTX-2.3 Refiner as the base model, the one-step SoL-Refiner outperforms all external refiners at 2K on the VBench and UniPercept averages, while at $3840\!\times\!2176$ it improves both metrics over the three-step LTX-2.3 Refiner. With the complete acceleration stack, SoL-Refiner achieves an $8.91\times$ speedup in refinement latency over the same baseline in our 2K latency setting. With MiniMax H3 as the base model, SoL-Refiner produces 2K videos in three refinement steps and is preferred over the official MiniMax H3 2K API in 87% of user-study judgments.
