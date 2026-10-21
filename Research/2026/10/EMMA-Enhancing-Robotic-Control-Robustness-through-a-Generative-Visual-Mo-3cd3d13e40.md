---
title: "EMMA: Enhancing Robotic Control Robustness through a Generative Visual Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2509.22407"
tags: ["EMMA", "DreamTransfer", "VLA增强"]
---

# EMMA: Enhancing Robotic Control Robustness through a Generative Visual Model

提出EMMA框架，包含多视图一致的扩散Transformer视频生成引擎DreamTransfer与自适应加权训练策略AdaMix，零样本视觉设定下真机任务相对仅用真实数据训练提升超92%，AdaMix再增17%。

[阅读原文](https://arxiv.org/abs/2509.22407)

## 内容

arXiv:2509.22407v3 Announce Type: replace
Abstract: The generalization of vision-language-action (VLA) models heavily relies on diverse training data. However, acquiring large-scale robot manipulation data across varied object appearances is costly and labor-intensive. To address this, we introduce Embodied Manipulation Media Adaptation (EMMA), a framework for augmenting VLA policies that combines a generative data engine with an effective training pipeline. We introduce DreamTransfer, a diffusion Transformer-based architecture for generating multi-view consistent and geometrically plausible embodied manipulation videos. It supports text-driven video editing on foreground, background and lighting while preserving 3D structure and geometric fidelity. We also utilize a hybrid training set of real and generated data and propose AdaMix to enhance the training process. AdaMix is a training strategy that adaptively weights samples according to policy performance to emphasize challenging samples. Evaluations show DreamTransfer outperforms previous video generation models in multi-view consistency, geometric fidelity, and text-conditioning precision. In real-world robotic tasks with zero-shot visual settings, our framework achieves a relative performance increase of over 92% compared to training with real data alone, and improves by an additional 17% with AdaMix.
