---
title: "LIPAR: Training-free Latent Inter-Frame Pruning with Attention Recovery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.05811"
tags: ["LIPAR", "视频生成加速", "注意力恢复"]
---

# LIPAR: Training-free Latent Inter-Frame Pruning with Attention Recovery

提出LIPAR免训练框架，利用视频潜变量时间冗余跳过重复计算，生成吞吐提升1.45倍。

[阅读原文](https://arxiv.org/abs/2603.05811)

## 内容

arXiv:2603.05811v3 Announce Type: replace
Abstract: Video generation enables text-to-video synthesis, video editing, and motion-controlled content creation. However, current video generation models suffer from high computational latency, rendering true real-time capabilities infeasible for downstream tasks. We address this limitation by exploiting the temporal redundancy inherent in video latent patches. To this end, we propose the Latent Inter-frame Pruning with Attention Recovery (LIPAR) framework, which detects and skips recomputing duplicated latent patches. Additionally, we introduce a novel Attention Recovery mechanism that approximates the attention values of pruned tokens, thereby removing visual artifacts arising from naively applying the pruning method. Empirically, our method increases generation throughput by $1.45\times$, on average achieving 12.2 FPS on an NVIDIA A6000 compared to the baseline 8.4 FPS. The proposed method does not compromise generation quality and can be seamlessly integrated with Diffusion Transformer without additional training. Our approach effectively bridges the gap between traditional compression algorithms and modern generative pipelines.
