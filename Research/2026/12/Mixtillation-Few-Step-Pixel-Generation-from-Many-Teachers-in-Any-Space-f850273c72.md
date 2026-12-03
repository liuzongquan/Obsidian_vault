---
title: "Mixtillation: Few-Step Pixel Generation from Many Teachers in Any Space"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03511"
tags: ["Mixtillation", "少步生成", "蒸馏"]
---

# Mixtillation: Few-Step Pixel Generation from Many Teachers in Any Space

提出Mixtillation将异构教师蒸馏为像素学生，实现少步图像生成SOTA。

[阅读原文](https://arxiv.org/abs/2612.03511)

## 内容

arXiv:2612.03511v1 Announce Type: cross
Abstract: Few-step image generators are distilled from a single teacher. Combining complementary teachers is desirable, but they often differ in architecture, resolution, and even generation space, latent or pixels. We view distillation from heterogeneous teachers as reward tilting: one teacher, the prior, defines the distribution the student learns, and every other teacher, as a judge, tilts it towards its preferences. We argue that this split is natural because distributions may conflict across teachers, whereas rewards simply add. Our method, Mixtillation, distills multiple heterogeneous teachers into one pixel student without needing a learned mapping between spaces or extra trained networks for additional judges. Over all 26 role assignments of three teachers, we find that one prior suffices. With a 3B pixel model as the prior, and a latent model and a $512^2$ pixel model as judges, we obtain a state-of-the-art few-step pixel generator that surpasses its 100-step prior in preference score, image quality, and prompt following.
