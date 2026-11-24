---
title: "Generalizable Variable-Rate Adaptation for Image Coding for Machines"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29914"
tags: ["ICM", "可变码率", "蒸馏框架"]
---

# Generalizable Variable-Rate Adaptation for Image Coding for Machines

提出与损失无关的蒸馏框架，用固定码率教师模型训练可变码率学生模型，实现单模型连续码率控制。

[阅读原文](https://arxiv.org/abs/2611.29914)

## 内容

arXiv:2611.29914v1 Announce Type: cross
Abstract: Image Coding for Machines (ICM) aims to preserve task-relevant information for machine vision under limited bitrates. However, most ICM models are trained for a fixed operating point, and extending them to variable-rate compression is challenging because their training objectives differ across tasks and model designs. In this paper, we propose a loss-agnostic distillation framework for variable-rate ICM. A pretrained fixed-rate ICM model is used as a frozen teacher, while a student model learns variable-rate behavior through importance-adaptive quantization and distillation-based optimization. This enables continuous bitrate control with a single model while preserving task-relevant latent components, without requiring the original task-specific loss or downstream task labels. Experiments based on existing ICM models demonstrate that the proposed method provides continuous bitrate control and achieves competitive recognition performance compared with the fixed-rate models.
