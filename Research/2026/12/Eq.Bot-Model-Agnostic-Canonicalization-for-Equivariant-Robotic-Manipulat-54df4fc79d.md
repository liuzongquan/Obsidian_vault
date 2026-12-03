---
title: "Eq.Bot: Model-Agnostic Canonicalization for Equivariant Robotic Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40348"
tags: ["Eq.Bot", "等变性", "机器人操作"]
---

# Eq.Bot: Model-Agnostic Canonicalization for Equivariant Robotic Manipulation

提出模型无关的规范化框架EqBot，将观测对齐到学习到的规范帧，提升对旋转等几何变换的鲁棒性。

[阅读原文](https://arxiv.org/abs/2611.40348)

## 内容

arXiv:2611.40348v2 Announce Type: replace-cross
Abstract: Robotic manipulation is shifting from task-specific learning towards general-purpose vision-language-action (VLA) models. Despite their strong semantic generalization, these models remain sensitive to geometric transformations such as rotations. Existing approaches introduce equivariance through specialized architectures or symmetrization, often requiring network modifications or repeated policy evaluations. Meanwhile, heterogeneous action representations across VLA architectures further complicate maintaining geometric consistency. Inspired by human spatial reasoning, we propose EqBot, a model-agnostic canonicalization framework grounded in group equivariance for geometrically consistent robotic manipulation. EqBot aligns observations to a learned canonical frame, evaluates the base policy once, and recovers actions in the original coordinates through representation-specific mappings, preserving the policy's internal architecture. Experiments across four simulation benchmarks and three real-world tasks demonstrate improved manipulation performance across CNN- and Transformer-based policies of different scales while introducing modest inference overhead. The project website is available at: https://dj9425.github.io/Eq.Bot.
