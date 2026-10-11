---
title: "Recompose and Refine Latent Reasoning Flows for Vision-Language-Action Models"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 79
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12090"
tags: ["FLOWMEM", "VLA", "潜推理记忆"]
---

# Recompose and Refine Latent Reasoning Flows for Vision-Language-Action Models

FLOWMEM复用VLA模型成功的潜推理片段，RoboMME与LIBERO-Plus成功率分别提升1.7与4.1个百分点。

[阅读原文](https://arxiv.org/abs/2610.12090)

## 内容

arXiv:2610.12090v1 Announce Type: new
Abstract: Latent reasoning enables vision-language-action (VLA) models to transform multimodal observations into task-relevant internal states before generating continuous robot actions. While existing methods learn to generate or refine such states for each policy query, they discard successful reasoning after execution and therefore reconstruct similar computation from scratch. We present Reasoning and Flow Memory (FLOWMEM), a unified VLA model that turns successful latent computation into reusable reasoning experience. Rather than appending a fixed retrieved context, FLOWMEM dynamically retrieves and recomposes compatible latent fragments as the embodied context evolves, forming a reasoning route that follows the temporal structure and progress of successful computation. The route is then refined using current visual and proprioceptive evidence before it conditions action generation. Experiments on RoboMME and LIBERO-Plus show that FLOWMEM attains 48.0% and 77.3% success, outperforming memory-free policies by 1.7 and 4.1 percentage points, respectively. These results demonstrate the value of reusing successful latent computation for closed-loop VLA control.
