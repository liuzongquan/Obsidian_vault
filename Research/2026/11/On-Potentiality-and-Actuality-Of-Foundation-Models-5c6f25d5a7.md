---
title: "On Potentiality and Actuality Of Foundation Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32991"
tags: ["潜力原则", "Shift Adapter", "LoRA"]
---

# On Potentiality and Actuality Of Foundation Models

分析适应更新中的共享常量分量，提出潜力原则：基础模型已含任务能力，常数逐层偏移可复现LoRA/全微调。

[阅读原文](https://arxiv.org/abs/2611.32991)

## 内容

arXiv:2611.32991v1 Announce Type: cross
Abstract: Foundation models are built through large-scale pretraining, often followed by post-training, and are then adapted to specific tasks and behaviors. But, does the adaptation add truly new capabilities, or the base model already holds it? We decompose the update induced by different adaptations into a component shared across all inputs and a residual that varies with the input. We find that the shared component suffices for most of the adaptation gain and can be learned directly: a shift adapter that learns a constant vector per layer, identical for every input, reproduces the behavior of LoRA and full fine-tuning. We call this the potentiality principle of foundation models: the base model already contains the capacity needed for task-specific expertise. To adapt to a new task, the model just needs to be actualized, i.e., pushed in a certain direction via a constant, input-independent shift. We show the implications of this principle on parameter-efficient adaptation, steering, and convergence across models, and how it explains the neural thickets phenomenon.
