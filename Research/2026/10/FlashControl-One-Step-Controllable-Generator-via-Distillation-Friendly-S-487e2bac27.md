---
title: "FlashControl: One-Step Controllable Generator via Distillation-Friendly Single-Stream Teachers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22537"
tags: ["FlashControl", "一步生成", "可控扩散"]
---

# FlashControl: One-Step Controllable Generator via Distillation-Friendly Single-Stream Teachers

先微调部分层得到单流多步可控模型DeltaControl，再步蒸馏得到单次前向的一步可控生成模型FlashControl。

[阅读原文](https://arxiv.org/abs/2610.22537)

## 内容

arXiv:2610.22537v1 Announce Type: new
Abstract: Diffusion models have become a leading approach in visual generative modeling, particularly effective in text-to-image and controllable generation. Their main drawback is slow inference as it requires many sampling steps. While recent distillation methods enable one-step text-to-image generation, extending these techniques to controllable generation is still challenging. Existing controllable models, such as ControlNet, rely on dual-branch design that make distillation difficult. In this work, we adopt a simpler strategy. Instead of adding extra conditional branches, we finetune a selected subset of layers in the original text-to-image diffusion model to directly enable controllable generation. This results in DeltaControl, a single-flow, multi-step diffusion model capable of supporting spatial-condition generation while matching the performance of dual-branch approaches. Building on this teacher model, we further apply step-distillation to obtain FlashControl, a one-step model capable of spatial controllable generation with a single forward pass.
