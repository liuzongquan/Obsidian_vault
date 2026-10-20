---
title: "Accelerating Spatio-Temporal Attention for Video Diffusion on TPUs"
source: "Google Developers Blog"
category: "技术工程"
score: 80
published: ""
link: "https://developers.googleblog.com/accelerating-spatio-temporal-attention-for-video-diffusion-on-tpus/"
tags: ["Sparse VideoGen", "TPU", "1.69倍加速"]
---

# Accelerating Spatio-Temporal Attention for Video Diffusion on TPUs

Google 优化 Splash Attention 内核配合稀疏注意力掩码，在 TPU 上实现 1440p 视频生成 1.69 倍加速。

[阅读原文](https://developers.googleblog.com/accelerating-spatio-temporal-attention-for-video-diffusion-on-tpus/)

## 内容

To address the quadratic latency bottleneck of self-attention in high-resolution video diffusion models, developers implemented Sparse VideoGen (SVG) to dynamically route attention heads to highly structured spatial or temporal sparse masks. Translating this algorithmic sparsity into physical hardware speedups on TPUs required optimizing the Splash Attention kernel by bypassing empty memory tiles, restricting exact coordinate masking strictly to boundary tiles, and permuting token memory layouts into temporal-major order for contiguous access. By aligning these sparse masks with actual hardware tile execution, the combined optimizations significantly reduced wasted matrix operations and achieved up to a 1.69x end-to-end inference speedup for 1440p video generation.
