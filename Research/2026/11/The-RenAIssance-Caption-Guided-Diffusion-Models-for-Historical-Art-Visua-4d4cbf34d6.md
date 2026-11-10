---
title: "The RenAIssance: Caption-Guided Diffusion Models for Historical-Art Visual Media"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10599"
tags: ["RenAIssance", "历史艺术LoRA", "BLIP描述"]
---

# The RenAIssance: Caption-Guided Diffusion Models for Historical-Art Visual Media

用BLIP生成约1.5万图文对训练LoRA，使SD生成历史艺术风格图像。

[阅读原文](https://arxiv.org/abs/2611.10599)

## 内容

arXiv:2611.10599v1 Announce Type: cross
Abstract: Generative AI can expand cultural collections into prompt-responsive visual media, but historical artworks rarely provide the paired descriptions needed to adapt modern image generators. We present The RenAIssance, a scalable pipeline that turns a collection of historical European artworks into a reusable text-to-image media resource. The pipeline generates scene-level captions with BLIP and uses the resulting approximately 15,000 image--text pairs from DEArt to train a compact LoRA adapter for Stable Diffusion v1.5. The adapter shifts generated images toward the historical-art distribution while retaining the base model's ability to render novel concepts. On historical and contemporary prompts of different lengths, it improves FID to the DEArt reference distribution in every setting with only a modest decrease in CLIP text--image similarity. Qualitative results show that the same adapter can render both period-appropriate subjects and contemporary concepts in a coherent historical visual language. By decoupling a reusable style representation from the base generator, the approach offers a practical building block for controllable historical-art media creation, interactive authoring, and rich-media experiences.
