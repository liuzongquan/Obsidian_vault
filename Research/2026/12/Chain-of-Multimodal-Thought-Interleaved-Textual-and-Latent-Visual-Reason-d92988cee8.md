---
title: "Chain-of-Multimodal-Thought: Interleaved Textual and Latent Visual Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04778"
tags: ["CoMT", "多模态思维链", "潜在视觉推理"]
---

# Chain-of-Multimodal-Thought: Interleaved Textual and Latent Visual Reasoning

提出Chain-of-Multimodal-Thought交错文本与连续视觉思维，16个多模态基准平均超CoVT-4B 4.8分。

[阅读原文](https://arxiv.org/abs/2612.04778)

## 内容

arXiv:2612.04778v1 Announce Type: new
Abstract: Textual chain-of-thought (CoT) helps language models solve complex problems through intermediate reasoning steps expressed in words, but visual details such as depth and object boundaries are difficult to describe precisely in text. Latent visual CoT can encode these details in continuous visual tokens, though gains in perception can come at the cost of analytical reasoning. We introduce Chain-of-Multimodal-Thought (CoMT), which interleaves free-form text with continuous visual thoughts to improve perceptual reasoning while preserving the analytical strengths of textual CoT. The model begins with a visual summary of the scene and generates object-level visual latents as it refers to individual objects in the text. During supervised warm-up, we distill knowledge from three frozen vision experts into these latents. DINOv2 and Depth Anything V2 supervise scene semantics and depth, respectively, while SAM 3 provides instance-level supervision for localizing individual objects. To encourage the model to use its visual latents, we block direct attention from text tokens to image patches on a random subset of warm-up examples. We then post-train CoMT with reinforcement learning (RL). The sequence-level reward includes depth and object-grounding terms only for correctly answered natural-image questions, while on-policy distillation from a text-only teacher guides the textual reasoning steps on math and chart questions. Across 16 multimodal benchmarks, CoMT outperforms CoVT-4B by 4.8 points on average. Compared with Vero, a text-only RL baseline trained from the same base model on the same RL data, CoMT improves average accuracy on perception-centric benchmarks by 2.0 points and maintains comparable average scores on text reasoning-centric benchmarks.
