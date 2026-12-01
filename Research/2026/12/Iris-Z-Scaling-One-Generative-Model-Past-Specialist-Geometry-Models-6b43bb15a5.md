---
title: "Iris-Z: Scaling One Generative Model Past Specialist Geometry Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.16010"
tags: ["Iris-Z", "单目几何", "统一生成模型"]
---

# Iris-Z: Scaling One Generative Model Past Specialist Geometry Models

提出通用图像生成器Iris-Z，同一套权重兼顾RGBD生成与深度估计，规模扩大后超越专业几何模型。

[阅读原文](https://arxiv.org/abs/2611.16010)

## 内容

arXiv:2611.16010v2 Announce Type: replace-cross
Abstract: Language modeling moved from many task-specific networks to one generative model that handles every task and keeps improving with more data, parameters and compute. We believe the same applies to computer vision, 3D and spatial understanding, and that effort should go into general architectures trained at scale rather than into task-specific designs. We test this idea on monocular geometry, a problem that specialized architectures have dominated for years. Iris-Z is a general image generator that produces appearance and geometry together. The same weights perform text-to-RGBD generation, RGB-to-depth estimation and depth-to-RGB generation. At scale, Iris-Z surpasses state-of-the-art specialists on established depth benchmarks, with no task-specific layers and without losing the generative abilities of its base model.
