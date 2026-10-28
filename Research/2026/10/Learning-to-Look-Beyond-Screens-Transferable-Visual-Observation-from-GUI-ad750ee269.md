---
title: "Learning to Look Beyond Screens: Transferable Visual Observation from GUI Grounding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37093"
tags: ["LBS", "GUI定位", "主动视觉"]
---

# Learning to Look Beyond Screens: Transferable Visual Observation from GUI Grounding

提出LBS以GUI定位轨迹监督初始化并强化学习多轮裁剪观察，使Qwen3.5与Qwen3.8骨干在固定推理设置下稳定提升并迁移到感知基准。

[阅读原文](https://arxiv.org/abs/2610.37093)

## 内容

arXiv:2610.37093v1 Announce Type: cross
Abstract: Visual perception is evolving from passive recognition toward active, task-oriented observation. We investigate GUI grounding as a scalable source of spatial supervision for learning observation behaviors that transfer beyond interfaces. We introduce LBS (Look Beyond Screens), a vision-language model trained through supervised initialization on teacher-generated GUI grounding trajectories, followed by reinforcement learning for multi-turn crop-and-inspect decisions. Under fixed inference settings, LBS models based on Qwen3.5-35B-A3B and Qwen3.8-27B consistently improve over their corresponding baselines. Gains beyond supervised fine-tuning transfer to PerceptionBench for both backbones and to HR-Bench and ChartQAPro for Qwen3.5-35B-A3B, supporting observation strategies that generalize beyond GUI-specific imitation. Further analysis suggests complementary roles for the two stages: SFT establishes visual inspection primitives, while RL improves their downstream effectiveness. These findings support GUI grounding as a practical supervision paradigm for transferable active visual perception and broader multimodal reasoning. Our code and model are publicly available at https://github.com/inclusionAI/UI-Venus/tree/LBS and https://huggingface.co/inclusionAI/LBS-27B, respectively.
