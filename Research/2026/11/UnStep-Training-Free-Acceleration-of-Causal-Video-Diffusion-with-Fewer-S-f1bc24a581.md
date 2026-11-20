---
title: "UnStep: Training-Free Acceleration of Causal Video Diffusion with Fewer Steps Than Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.32518"
tags: ["UnStep", "因果视频扩散", "免训练加速"]
---

# UnStep: Training-Free Acceleration of Causal Video Diffusion with Fewer Steps Than Distillation

提出免训练推理加速方案，用去噪回退与截断SVD补偿步数缩减，单H100达50FPS、GB200达77FPS且无质量损失。

[阅读原文](https://arxiv.org/abs/2609.32518)

## 内容

arXiv:2609.32518v2 Announce Type: replace
Abstract: Distilling bidirectional multi-step video diffusion transformers into few-step causal models has become a common approach for streaming video generation. While these few-step students are significantly faster than the teachers they are distilled from, they remain slow for real-time generation. In this work we present UnStep, a training-free wrapper that accelerates few-step causal video models at inference by running them with fewer diffusion transformer (DiT) steps than during distillation and limiting the temporal window retained in the attention KV cache. We propose two inference-only mechanisms to recover quality lost by step reduction and attention windowing: renoising the generated latent frames to a near-clean level and reusing the existing clean-cache pass to refine them, and applying truncated SVD to the DiT attention value and output projections. We also accelerate inference with a quality-preserving runtime stack for the DiT and VAE decoder, including more efficient attention calls and KV indexing, fused Triton RoPE with cached coefficients, and VAE decoding with optimized memory layout, precision, and convolution kernels. By reducing computation and optimizing the runtime stack, UnStep sets a new throughput regime for causal video diffusion, by running substantially faster than current methods, reaching 50 FPS on a single H100 without quality loss, and 77 FPS on GB200, all without retraining.
