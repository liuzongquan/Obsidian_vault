---
title: "Chain-of-Spatial-Thoughts: Architecture-Agnostic Spatial Grounding for Vision Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.10278"
tags: ["Space Tokens", "空间推理", "VLM"]
---

# Chain-of-Spatial-Thoughts: Architecture-Agnostic Spatial Grounding for Vision Language Models

提出架构无关的连续空间token框架，把3D几何与物体空间属性蒸馏进潜token供思维链使用，VSI-Bench上InternVL3-8B提升13.8点。

[阅读原文](https://arxiv.org/abs/2608.10278)

## 内容

arXiv:2608.10278v2 Announce Type: replace
Abstract: Spatial understanding is fundamental to embodied intelligence, underpinning applications such as robotic manipulation, embodied navigation, and autonomous driving. Although recent vision-language models (VLMs) have achieved impressive performance on spatial reasoning benchmarks, state-of-the-art approaches typically rely on additional spatial encoders or architectural modifications during inference, increasing computational cost. We introduce Space Tokens, a lightweight, architecture-agnostic framework that equips VLMs with explicit continuous spatial representations without requiring additional inference-time modules. By distilling scene-level 3D geometry and object-centric spatial attributes into continuous latent tokens, our method enables these modalities to be directly incorporated into a chain-of-thought reasoning process, thereby improving the VLM's spatial reasoning capabilities. At the same time, the learned representations can be explicitly decoded to verify the meaningful geometric information, while the unified token interface remains extensible to additional modalities. Experiments on VSI-Bench improve InternVL3-8B by 13.8 percentage points, Qwen3-VL-8B by 4.3 percentage points and SenseNova-SI-1.3 by 1.4 percentage points, while achieving state-of-the-art performance on object size (79.0%) and room size estimation (76.7%). These results demonstrate that continuous spatial tokens provide an effective, interpretable, and computationally efficient mechanism for integrating geometric reasoning into large vision-language models. The project page is at: https://mmahdavian.github.io/chain-of-spatial-thoughts/
