---
title: "Image Generation with a Sphere Encoder"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.15030"
tags: ["Sphere Encoder", "单步生成", "球面潜空间"]
---

# Image Generation with a Sphere Encoder

提出Sphere Encoder，学习将图像均匀映射到球面潜空间，仅解码随机球面点即可单次前向生成图像，成本远低于多步扩散。

[阅读原文](https://arxiv.org/abs/2602.15030)

## 内容

arXiv:2602.15030v2 Announce Type: replace
Abstract: We introduce the Sphere Encoder, an efficient generative framework capable of producing images in a single forward pass and competing with many-step diffusion models using fewer than five steps. Our approach works by learning an encoder that maps natural images uniformly onto a spherical latent space, and a decoder that maps random latent vectors back to the image space. Trained solely through image reconstruction losses, the model generates an image by simply decoding a random point on the sphere. Our architecture naturally supports conditional generation, and looping the encoder/decoder a few times can further enhance image quality. Across several datasets, the sphere encoder approach yields performance competitive with state of the art diffusions, but with a small fraction of the inference cost. Project page is available at https://sphere-encoder.github.io .
