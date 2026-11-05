---
title: "Beyond Scene Shortcuts: Action-Centric Video-Text Alignment for Fine-Grained Action Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06302"
tags: ["STARR", "视频-文本对齐", "FineActionVLM-R1"]
---

# Beyond Scene Shortcuts: Action-Centric Video-Text Alignment for Fine-Grained Action Understanding

提出STARR框架通过动作-环境解耦与注意力一致性奖励缓解场景捷径幻觉，MotionBench平均提升3.01个百分点。

[阅读原文](https://arxiv.org/abs/2611.06302)

## 内容

arXiv:2611.06302v1 Announce Type: new
Abstract: Fine-grained action understanding requires vision-language models to ground what an agent does, how it acts, and why it acts in spatio-temporal evidence. However, richer supervision can backfire: fine-tuned models may generate detailed action descriptions grounded in static scenes and salient objects rather than motion, a failure we call Environment-Grounded Action Hallucination (EGAH). To mitigate EGAH, we propose Staged Attention Rectification and Reinforcement (STARR), an action-centric video-text alignment framework that breaks scene-action shortcuts through Action-Environment Dissociation and reinforces action-focused grounding with an Attention Consistency Reward within Group Relative Policy Optimization. We further construct FineActionR&R, combining temporally localized captions with hierarchical and temporal-causal reasoning data. Built on Qwen2.5-VL-7B, FineActionVLM-R1 improves average MotionBench accuracy by 3.01 percentage points over its base model and achieves 91.50% on HAU-MCQ-Bench. Qualitative comparisons further indicate more faithful fine-grained action descriptions with fewer environment-induced hallucinations.
