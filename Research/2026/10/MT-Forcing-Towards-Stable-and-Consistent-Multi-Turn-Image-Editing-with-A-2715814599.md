---
title: "MT Forcing: Towards Stable and Consistent Multi-Turn Image Editing with Autoregressive Diffusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25404"
tags: ["MT Forcing", "多轮图像编辑", "自回归扩散"]
---

# MT Forcing: Towards Stable and Consistent Multi-Turn Image Editing with Autoregressive Diffusion

提出MT Forcing训练范式，用单轮分布匹配蒸馏与教师强制引导，缓解多轮图像编辑的画质漂移与内容不一致。

[阅读原文](https://arxiv.org/abs/2610.25404)

## 内容

arXiv:2610.25404v1 Announce Type: new
Abstract: Multi-turn image editing aims to modify an image according to a sequence of instructions, enabling more effective interactive visual content creation for users. However, existing methods often exhibit noticeable drift after only a few editing turns, manifesting in two aspects: 1) unstable visual quality, with accumulating artifacts and degraded details; and 2) inconsistent image content, with unintended changes to preserved regions and prior edits. To address these challenges, we propose MT Forcing, a novel training paradigm for multi-turn image editing with unified multimodal models (UMMs) based on autoregressive diffusion. Specifically, we propose Single-Turn Distribution Matching Distillation (Single-Turn DMD), which supervises student self-rollouts with a teacher that applies cumulative edits to the source image in a single turn, providing visual-quality guidance without recursive error accumulation. Additionally, we introduce Teacher-Forcing Guidance, which supervises history-dependent transitions on reference trajectories during warmup and as a regularizer during distillation, encouraging cross-turn content consistency beyond what per-turn distribution matching alone can ensure. Extensive experiments demonstrate that our approach significantly improves the multi-turn image editing capabilities of UMMs, yielding more stable visual quality and stronger cross-turn consistency.
