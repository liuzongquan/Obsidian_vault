---
title: "MemWM: Associative Memory-Enhanced Latent World Models for Long-Horizon Planning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19683"
tags: ["MemWM", "潜在世界模型", "联想记忆"]
---

# MemWM: Associative Memory-Enhanced Latent World Models for Long-Horizon Planning

提出记忆增强潜在世界模型MemWM，用内容可寻址记忆库与多样性损失，在四个任务上平均成功率89.9%。

[阅读原文](https://arxiv.org/abs/2610.19683)

## 内容

arXiv:2610.19683v2 Announce Type: replace-cross
Abstract: World models trained via latent dynamics offer a scalable path for embodied planning, yet existing methods suffer from representational collapse, computational overhead, and limited long-horizon capability. We introduce MemWM, a memory-enhanced latent world model that augments JEPA-style prediction with a content-addressable memory bank. MemWM learns high-level representations directly from observations and uses them to condition predictions via adaptive layer normalization, complementing low-level action-conditioned dynamics within a shared latent space. To prevent memory slots from collapsing into identical representations, we propose two complementary losses that encourage structural diversity across slots and balanced utilization across time steps. On PushT, TwoRoom, Reacher, and OGBCube, MemWM attains an average success rate of 89.9%, matching DINO-WM (89.3%) while using 4$\times$ fewer trainable parameters and no pretrained encoder, and improving over LeWM by 4.1%.
