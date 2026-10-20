---
title: "Structure-Semantic Co-optimized Latent Diffusion Model for Fast Visual Anagram Synthesis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.16241"
tags: ["视觉变位词", "S2CO", "潜在扩散"]
---

# Structure-Semantic Co-optimized Latent Diffusion Model for Fast Visual Anagram Synthesis

提出结构-语义协同优化框架S2CO，将并行去噪与对抗蒸馏潜扩散结合，实现更高质量、更快推理的视觉变位词图像生成。

[阅读原文](https://arxiv.org/abs/2606.16241)

## 内容

arXiv:2606.16241v4 Announce Type: replace
Abstract: Visual anagram is an intriguing form of art creation wherein a single image presents different conceptual interpretations under transformations such as flipping or rotation. Recent work has achieved visual anagram synthesis by leveraging pretrained text-to-image (T2I) diffusion models, yet still suffers from several key limitations including computational inefficiency, suboptimal aesthetic quality, and weak semantic fidelity and expressiveness. This work focuses on generating visual anagrams with substantially improved visual quality at minimal computational cost, thereby advancing intelligent creation of illusionary digital art. To increase image resolution while reducing time overhead, we adapt the cutting-edge parallel denoising algorithm from pixel-based T2I model to the adversarially distilled latent-based one, and accordingly propose a structure-semantic co-optimization (S2CO) framework to counteract the consequent visual degradation. As the core of our approach, S2CO framework comprises three key innovations: (\romannumeral1) null-text structure alignment optimization; (\romannumeral2) semantic enhancement optimization; (\romannumeral3) attention-guided noise fusion. Building upon these components, our method dubbed \textbf{S2CO-Anagram} is able to generate higher-resolution anagram images with noticeably superior visual harmony and semantic faithfulness than related SOTA approaches, all while achieving substantially faster inference speed. Code will be publicly available.
