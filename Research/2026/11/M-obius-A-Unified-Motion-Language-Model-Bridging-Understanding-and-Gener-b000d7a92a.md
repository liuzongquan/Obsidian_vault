---
title: "M\\\"obius: A Unified Motion-Language Model Bridging Understanding and Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05279"
tags: ["Möbius", "运动生成", "统一多模态"]
---

# M\"obius: A Unified Motion-Language Model Bridging Understanding and Generation

提出Möbius统一运动模型，在同一多模态空间完成理解、生成与编辑。

[阅读原文](https://arxiv.org/abs/2611.05279)

## 内容

arXiv:2611.05279v1 Announce Type: new
Abstract: We aim to build a truly unified motion model that can understand, generate, and edit human motion within a single framework. Existing motion UMMs remain only partially unified: motion understanding is handled by a language model, while generation is often delegated to a separate diffusion module operating over learned motion latents. We introduce M\"obius, which brings the entire diffusion process into the same multimodal representation space used for motion understanding. Clean motion, noisy motion, and text jointly participate in shared attention, while role-specific parameters process understanding and generation streams. Importantly, M\"obius operates directly on continuous frame-level raw motion, requiring neither discrete tokenization nor a pretrained motion VAE. This simple formulation naturally supports motion captioning, text-to-motion generation, temporal completion, and instruction-guided editing within a single model. On HumanML3D, M\"obius achieves state-of-the-art performance among unified motion models. Scaling to 1.7B parameters and 1,700 hours of motion data further demonstrates that our framework is both effective and scalable.
