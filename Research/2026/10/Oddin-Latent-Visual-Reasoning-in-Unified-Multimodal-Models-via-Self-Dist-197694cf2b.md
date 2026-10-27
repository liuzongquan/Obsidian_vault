---
title: "Oddin: Latent Visual Reasoning in Unified Multimodal Models via Self-Distillation from Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33062"
tags: ["Oddin", "潜在视觉推理", "统一多模态"]
---

# Oddin: Latent Visual Reasoning in Unified Multimodal Models via Self-Distillation from Image Generation

Oddin用紧凑潜变量token替代中间图像、由理解分支处理，通过离线自蒸馏训练，在七个视觉推理任务上平均超过交错生成基线与闭源VLM。

[阅读原文](https://arxiv.org/abs/2610.33062)

## 内容

arXiv:2610.33062v1 Announce Type: new
Abstract: Unified large multimodal models (ULMMs) are able to perform visual reasoning through interleaved text-image generation, but generating explicit intermediate images incurs significant computational overhead. While visual latent reasoning addresses this, most existing methods rely on vision-language models (VLMs) incapable of visual generation. We propose Oddin, a novel framework enabling latent visual reasoning in ULMMs. Oddin replaces intermediate images with compact latent tokens processed entirely by the understanding branch, reserving the generation branch for the final output image. We train the model via offline self-distillation with three objectives, final image generation losses, text distillation losses, and cross-entropy losses for special tokens. Oddin surpasses interleaved generation baselines and closed-source VLMs on average across seven VBVR-Pro visual reasoning tasks. Qualitative analysis reveals that latent tokens attend to relevant regions in an input image, demonstrating that ULMMs can perform complex visual reasoning without generating intermediate images.
