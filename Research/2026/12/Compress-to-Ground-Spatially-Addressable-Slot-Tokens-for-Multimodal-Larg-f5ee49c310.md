---
title: "Compress to Ground: Spatially Addressable Slot Tokens for Multimodal Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.01473"
tags: ["SAS Tokens", "槽位注意力", "视觉token压缩"]
---

# Compress to Ground: Spatially Addressable Slot Tokens for Multimodal Large Language Models

提出SAS Tokens，用Slot Attention得到可空间寻址的紧凑视觉token，视觉token减少96%以上并提升定位得分。

[阅读原文](https://arxiv.org/abs/2608.01473)

## 内容

arXiv:2608.01473v3 Announce Type: replace-cross
Abstract: Multimodal large language models (MLLMs) for scene understanding face a joint challenge: driving down the cost of visual inputs through compression while enabling generated answers to reference identifiable image regions. Explicit spatial references make model outputs easier to explain and can facilitate semantic tracking of object interactions, both of which are crucial for surgical scene understanding in robotic surgery. We introduce Spatially Addressable Slot Tokens (SAS Tokens), compact token representations of image regions discovered through self-supervised Slot Attention (SA), which serve as both visual inputs and spatial referents for generated answers. Slot tokens are enriched with the appearance of their corresponding regions, and each is associated with an explicit area ID. This allows a grounding curriculum that uses supervision from semantic descriptors, area IDs, and localization to transfer SA latent knowledge and image-specific object-to-area correspondence into the language space, while progressively internalizing such knowledge before inference. We evaluate our method on four surgical datasets covering recognition, localization, and visual question answering. Our method reduces the visual-token count by over 96% relative to the dense baseline and achieves the highest grounding scores among the evaluated state-of-the-art compression methods, significantly reducing the performance gap compared with dense tokenization. Code is available at https://github.com/PCASOlab/SAS-Token.
