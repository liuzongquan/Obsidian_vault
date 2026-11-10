---
title: "Disentangled Stylized Image Generation via IP-Cross-Attention Rearrangement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10717"
tags: ["风格化生成", "IP交叉注意力", "内容泄漏"]
---

# Disentangled Stylized Image Generation via IP-Cross-Attention Rearrangement

提出基于IP交叉注意力重排与负内容引导的扩散风格化生成，缓解内容泄漏。

[阅读原文](https://arxiv.org/abs/2611.10717)

## 内容

arXiv:2611.10717v1 Announce Type: new
Abstract: With a solid theoretical foundation and pretraining on large-scale datasets, diffusion-based methods have achieved controllable generation leveraging text and image conditions, and generating excellent stylized images is possible using diffusion models. However, previous methods face significant challenges. First, because diffusion generation is iterative, the common approach of learning implicit style representations via cycle-consistency strategies is too costly and not well-suited to diffusion, even for LoRA-based methods. Second, decoupling style is difficult in the latent space of diffusion models. Representations of attributes are coupled in the latent space of diffusion models; thus, extracting style attributes with diffusion models usually suffers from the issue of content leakage. Furthermore, because style is hard to represent in natural language, capturing style using text prompts or textual inversion is deficient. In this paper, we propose a method for achieving disentangled stylized image generation through IP-cross-attention rearrangement, based on our experimental observations. We also propose negative content guidance, inspired by classifier-free guidance, to reduce content leakage in stylized image generation.
