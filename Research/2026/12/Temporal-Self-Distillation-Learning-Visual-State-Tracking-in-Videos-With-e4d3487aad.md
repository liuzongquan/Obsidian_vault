---
title: "Temporal Self-Distillation: Learning Visual State Tracking in Videos Without Supervision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.04203"
tags: ["S3T", "自蒸馏", "视频状态跟踪"]
---

# Temporal Self-Distillation: Learning Visual State Tracking in Videos Without Supervision

用同一视频的密集时序视图作教师、稀疏视图作学生做自蒸馏，无标签提升VSTAT准确率最多2.61点，并可泛化到更长真实视频。

[阅读原文](https://arxiv.org/abs/2609.04203)

## 内容

arXiv:2609.04203v2 Announce Type: replace
Abstract: We introduce S$^3$T (Self-Supervised Self-Distillation over Time), which, to the best of our knowledge, is the first fully self-contained self-distillation framework for improving continuous video state tracking. Our method is motivated by the hypothesis that denser temporal observations of the same video enable more accurate estimation of its running state, providing a valuable supervisory signal for long-horizon state tracking in Video-LLMs. Specifically, the temporally dense view serves as the teacher, while a sparse-view student with the same model parameters learns to match the teacher's next-token distribution. This allows the model to learn directly from its own predictions, without labels, a separate teacher model, or external rewards. Our experiments show that S$^3$T improves VSTAT accuracy by up to $2.61$ points across backbones, while prior self-evolving methods show little improvement. Despite training only on $20$-second synthetic clips, S$^3$T generalizes to videos up to $100$ seconds and transfers to real videos.
