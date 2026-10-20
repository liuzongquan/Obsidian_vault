---
title: "Omni-RS: Unifying Multi-Task Understanding and Generation in Remote Sensing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18323"
tags: ["Omni-RS", "遥感统一模型", "场景引导训练"]
---

# Omni-RS: Unifying Multi-Task Understanding and Generation in Remote Sensing

提出Omni-RS统一框架，用场景引导两阶段训练让MLLM隐状态指导扩散Transformer，支持4类遥感理解与5类生成任务。

[阅读原文](https://arxiv.org/abs/2610.18323)

## 内容

arXiv:2610.18323v2 Announce Type: replace
Abstract: Practical remote sensing applications often require both understanding and generation capabilities for the same geographic scene. However, most existing methods address either understanding or generation in isolation, while existing unified remote sensing models' generative ability is limited to text-to-image. To bridge this gap, we propose Omni-RS, a unified framework supporting four remote sensing understanding tasks and five generation tasks. Specifically, we introduce the "Scene-Guided Two-Stage Training" strategy, which first adapts a multimodal large language model to remote sensing understanding and then uses its hidden states to guide a diffusion transformer for image generation. To enable joint learning across diverse generation tasks, we construct UniGen, a unified multi-task generation dataset, by organizing heterogeneous remote sensing data into a unified format. Furthermore, we introduce "Detailed Visual Conditioning", which uses visual conditions encoded by a VAE to guide the generation process, thereby supporting additional generation tasks that require reference images. Extensive experiments demonstrate that Omni-RS performs exceptionally well in understanding tasks and has achieved outstanding results in a variety of generative tasks.
