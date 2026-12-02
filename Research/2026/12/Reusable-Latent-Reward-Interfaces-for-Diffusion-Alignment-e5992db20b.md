---
title: "Reusable Latent Reward Interfaces for Diffusion Alignment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02052"
tags: ["Latent Critic", "扩散对齐", "隐奖励"]
---

# Reusable Latent Reward Interfaces for Diffusion Alignment

提出可复用隐奖励接口Latent Critic与Latent Bridge，无需解码即可在任意噪声级评估偏好，可跨生成器复用并加速对齐。

[阅读原文](https://arxiv.org/abs/2612.02052)

## 内容

arXiv:2612.02052v1 Announce Type: cross
Abstract: Reward-based alignment has become a key technique for improving diffusion and flow models. Existing reward models, however, operate on decoded images and recent latent reward models remain tightly coupled to specific generators, requiring repeated large-scale preference training for each diffusion architecture. Consequently, latent reward evaluation has yet to become a reusable infrastructure for alignment. In this work, we target a reusable latent reward interface consisting of LATENT CRITIC and LATENT BRIDGE. LATENT CRITIC predicts human preference directly from noisy diffusion latents using features extracted from a frozen diffusion backbone, enabling decoding-free reward evaluation at arbitrary noise levels with a single forward pass. LATENT BRIDGE further aligns heterogeneous latent spaces to a shared canonical representation without additional preference annotations or retraining of the critic. Together, they amortize the cost of latent reward modeling across both architectures and alignment pipelines, replacing repeated large-scale preference training with inexpensive annotation-free latent adaptation. Experiments on multiple diffusion backbones demonstrate that the proposed framework enables a single frozen critic to be reused across heterogeneous generators for both post-training and inference-time alignment, while achieving up to 1.36 times faster post-training and 1.77 times faster inference without sacrificing alignment quality.
