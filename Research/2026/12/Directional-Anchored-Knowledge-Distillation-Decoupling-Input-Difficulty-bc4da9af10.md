---
title: "Directional Anchored Knowledge Distillation: Decoupling Input Difficulty from Target Reliability"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03713"
tags: ["DIAN-KD", "知识蒸馏", "锚定监督"]
---

# Directional Anchored Knowledge Distillation: Decoupling Input Difficulty from Target Reliability

DIAN-KD将学生输入难度与教师目标可靠性解耦，用干净视图锚定监督，CIFAR-100九个设置中七个取得最优。

[阅读原文](https://arxiv.org/abs/2612.03713)

## 内容

arXiv:2612.03713v1 Announce Type: new
Abstract: Standard knowledge distillation evaluates the student and teacher on the same input view, coupling how difficult that input is for the student with how reliable the teacher's target is on it. On perturbed or hard inputs, the teacher's own prediction can be unstable, and the student inherits that instability along with the supervision. We propose DIrectional ANchored Knowledge Distillation (DIAN-KD), which decouples these two factors by training the student on a challenging view of an input while anchoring part of its supervision to the teacher's prediction on a cleaner view of the same input. DIAN-KD combines matched and anchored supervision across two transformation families, augmentation and interpolation, which we show play complementary roles: anchoring augmented views, which perturb the input while preserving class identity, recovers teacher errors, while interpolated views, which can alter semantic content itself, contribute primarily to preserving teacher-correct behavior rather than error recovery. We further show the augmentation-anchoring benefit is strictly directional. Assigning the hard view to the student and the clean view to the teacher drives the gain, while reversing this assignment eliminates it entirely. To characterize these effects, we introduce a preservation-rescue decomposition that splits student accuracy on examples the teacher classifies correctly from examples it misclassifies. Across same-architecture and cross-architecture CIFAR-100 benchmarks, DIAN-KD achieves the best top-1 accuracy on 7 of 9 settings and remains competitive with recent methods on ImageNet.
