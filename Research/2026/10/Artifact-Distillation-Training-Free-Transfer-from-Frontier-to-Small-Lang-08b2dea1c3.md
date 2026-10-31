---
title: "Artifact Distillation: Training-Free Transfer from Frontier to Small Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37680"
tags: ["Artifact Distillation", "免训练迁移", "小模型"]
---

# Artifact Distillation: Training-Free Transfer from Frontier to Small Language Models

提出Artifact Distillation，用教师产出的解题流程库免梯度更新提升小模型，Haiku 4.5空间推理超Sonnet 4.5。

[阅读原文](https://arxiv.org/abs/2610.37680)

## 内容

arXiv:2610.37680v1 Announce Type: cross
Abstract: Closing the gap between frontier and smaller language models is usually approached by distillation: fine-tuning the small model (student) on a frontier model's (teacher) outputs, which binds transfer to training compute and leaves the transferred knowledge largely opaque. We propose Artifact Distillation: a teacher solves training instances and externalizes its problem-solving procedure into an artifact bank that a student queries at inference time, with no gradient updates. Across four LiveBench tasks, a bank written by Claude Opus 4.5 lets Claude Haiku 4.5 outperform unaided Claude Sonnet 4.5 on spatial reasoning (0.707 vs. 0.647) at 60% of its cost, and reach Sonnet 4.5's level on table joining at 89% of its cost. The same raw bank raises Qwen3.5-27B's pooled score from 0.730 to 0.800, showing that transfer is not confined to the teacher's model family.
