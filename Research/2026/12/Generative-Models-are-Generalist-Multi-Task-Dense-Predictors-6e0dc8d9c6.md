---
title: "Generative Models are Generalist Multi-Task Dense Predictors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41576"
tags: ["视频生成器", "稠密预测", "多任务"]
---

# Generative Models are Generalist Multi-Task Dense Predictors

研究将预训练视频生成器适配为通用多任务稠密预测器，任务头融合Transformer特征与潜变量。

[阅读原文](https://arxiv.org/abs/2611.41576)

## 内容

arXiv:2611.41576v1 Announce Type: new
Abstract: Transferring pretrained video generators to dense perception involves a central design choice: how to expose their learned representations to multi-task dense predictions. A common approach is to share not only the generative backbone but also its synthesis output space, casting semantic segmentation, metric depth, surface normals, and boundary detection as a unified reconstruction problem. We investigate how task-specific prediction heads can jointly use the internal transformer features and output latents of a shared pretrained video generator. Motivated by this observation, we introduce \method{}, a framework that adapts a pretrained video generator into a generalist dense predictor through supervised task-specific adaptation. Each task is equipped with a lightweight low-rank adapter and a task-specific prediction head, enabling diverse dense outputs without forcing them into a common generative space. Each prediction head fuses pre-projection transformer features with the predicted latent and produces task-specific dense outputs. Experiments on NYUD-v2, PASCAL-Context, and Cityscapes demonstrate the effectiveness of our framework across diverse dense prediction tasks. These results highlight the potential of pretrained video generators for multi-task scene understanding. We believe our approach advances the use of pretrained video generators for multi-task dense predictions.
