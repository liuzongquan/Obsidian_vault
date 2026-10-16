---
title: "Recovering Reliable Supervision via Critique-Guided On-Policy Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20572"
tags: ["CriticOPD", "在线蒸馏", "数学推理"]
---

# Recovering Reliable Supervision via Critique-Guided On-Policy Distillation

提出CriticOPD，利用教师错误识别修正不可恢复的在线蒸馏，在两个Qwen3学生与六个数学推理基准上超越OPD。

[阅读原文](https://arxiv.org/abs/2610.20572)

## 内容

arXiv:2610.20572v1 Announce Type: cross
Abstract: On-policy distillation (OPD) trains a student model on its own rollouts with token-level supervision from a teacher, assuming that the teacher can reach a correct answer from any prefix the student writes. We call this property the recoverability of the teacher and show it fails on incorrect rollouts: the teacher follows student errors, although it recognizes them. We propose CriticOPD, using error recognition to restore recoverability. The teacher critiques an incorrect rollout, allowing the student to rewrite its solution following the error. The resulting output, including the critique as privileged information, is scored by the teacher while the student uses the revision without the critique for training. On two Qwen3 students and six mathematical reasoning benchmarks, CriticOPD improves OPD, with the largest gains on competition problems.
