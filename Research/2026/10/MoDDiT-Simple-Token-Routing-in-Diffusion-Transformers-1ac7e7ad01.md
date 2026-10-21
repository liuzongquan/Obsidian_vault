---
title: "MoDDiT: Simple Token Routing in Diffusion Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28086"
tags: ["MoDDiT", "扩散Transformer", "token路由"]
---

# MoDDiT: Simple Token Routing in Diffusion Transformers

提出MoDDiT，在MLP与自注意力中独立路由token实现动态算力分配，最少仅处理12.5%的token，降低训练与推理成本并提升生成质量，可用于视频生成与蒸馏。

[阅读原文](https://arxiv.org/abs/2610.28086)

## 内容

arXiv:2610.28086v1 Announce Type: cross
Abstract: Real-time video generation, interactive world models, and on-device image synthesis are almost a reality. Diffusion Transformers (DiT) achieve excellent sample quality, shifting the bottleneck to the throughput of the models themselves. Natural images are inherently sparse, as large portions of an image are often background, contribute little to the scene content, and are easy to denoise. DiTs fail to exploit this sparsity, as they process image tokens statically and uniformly. We propose MoDDiT, a simple architecture modification that learns to route tokens through both MLP and self-attention operations. By routing tokens through both blocks independently, MoDDiT allows for dynamic compute allocation in MLPs that varies across tokens, images, and denoising timesteps. Using MoDDiT to train image generation models from scratch significantly reduces computational costs of training and inference, processing as few as 12.5% of the tokens. By increasing sparsity and model depth, MoDDiT reduces costs and improves generation performance over unrouted baselines. The learned allocation is interpretable, revealing how computation varies with visual content and noise level. We also use MoDDiT to train video generation models, where allocation correlates with motion, and to distill a dense bidirectional video model into a sparse autoregressive student.
