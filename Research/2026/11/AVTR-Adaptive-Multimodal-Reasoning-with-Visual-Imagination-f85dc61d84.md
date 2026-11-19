---
title: "AVTR: Adaptive Multimodal Reasoning with Visual Imagination"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24161"
tags: ["AVTR", "视觉想象", "多模态推理"]
---

# AVTR: Adaptive Multimodal Reasoning with Visual Imagination

提出AVTR，将视觉反思作为补充推理模态并学习路由选择，16个基准平均提升4.5分且推理延迟降低33%。

[阅读原文](https://arxiv.org/abs/2611.24161)

## 内容

arXiv:2611.24161v1 Announce Type: new
Abstract: Vision-Language Models increasingly rely on textual reasoning to solve advanced multimodal tasks. Despite its effectiveness, this paradigm faces two fundamental limitations. First, relying on textual reasoning alone can limit perceptual ability in vision-centric questions, where accurate answers depend on interpreting task-relevant visual evidence. Second, applying textual reasoning uniformly across inputs overlooks question-dependent variation in both reasoning modality and depth, often producing verbose and unnecessary traces when little logical inference is required. To this end, we propose Adaptive Visual-Textual Reasoning (AVTR), which introduces visual imagination as a complementary reasoning modality to textual thinking, enabling the model to revisit its visual observations and distill the salient evidence through generative visual reflection. Furthermore, we formulate reasoning-modality selection as a learned routing problem, allowing a single policy to adaptively harness the complementary strengths of visual reflection and textual reasoning in response to the perceptual and inferential demands of the input. Across 16 benchmarks, AVTR improves the average score by 4.5 points over Qwen3.5 baseline, while reducing inference latency by 33\%. It also scales effectively into a smaller size backbone, outperforming the evaluated 2B-scale baselines.
