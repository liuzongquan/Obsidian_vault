---
title: "Dual-Tuned Experts: Classifier-First Training for Model Merging"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.24465"
tags: ["Dual-Tuned Experts", "模型合并", "分类器优先"]
---

# Dual-Tuned Experts: Classifier-First Training for Model Merging

提出先冻结骨干训练分类器再固定分类器适配骨干的两阶段专家训练DTEs，可与现有合并算子组合，在视觉与语言模型合并上一致提升合并系统精度。

[阅读原文](https://arxiv.org/abs/2607.24465)

## 内容

arXiv:2607.24465v2 Announce Type: replace
Abstract: Model merging combines task-specific experts derived from a shared foundation model into a model that serves multiple tasks. While much research focuses on the merging operator, the training procedure used to obtain the experts is another important choice. We study classifier-first expert training under the standard task-aware merging evaluation protocol. We first show that classifier-only adaptation is a strong baseline for task-aware model merging, becoming particularly competitive as the number of tasks increases. However, for some tasks, it can leave notable performance gaps relative to backbone fine-tuned experts. Motivated by this observation, we introduce Dual-Tuned Experts (DTEs), a two-stage procedure that first learns a classifier on the frozen pre-trained backbone and then adapts the backbone while keeping that classifier fixed. The resulting experts can be combined with existing merging operators to improve merged-system accuracy. Our analyses of mode-connectivity and representation-preservation support the merged performance benefits obtained with DTEs. The same formulation applies to both vision and language model merging, accommodating learned text prompts in CLIP and linear classification heads in DINOv2 and Llama 3 8B. Across full-parameter vision fine-tuning and LoRA-based vision and language adaptation, DTEs consistently improve merged-system accuracy with existing merging operators.
