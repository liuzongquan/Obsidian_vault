---
title: "Perceive, Predict, and Plan: a Unified World Action Model for Egocentric Dexterous Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22363"
tags: ["P3-WAM", "灵巧操作", "世界动作模型"]
---

# Perceive, Predict, and Plan: a Unified World Action Model for Egocentric Dexterous Manipulation

提出统一世界动作模型P³-WAM，在共享权重下统一感知、预测与规划三种模式，提升灵巧操作规划质量。

[阅读原文](https://arxiv.org/abs/2610.22363)

## 内容

arXiv:2610.22363v2 Announce Type: replace
Abstract: We introduce P$^{3}$-WAM, a unified world action model for egocentric dexterous manipulation that learns 3D perception, action-conditioned prediction, and goal-directed planning through three complementary modes: Perceive, which reconstructs articulated hand motion and camera trajectories from video; Predict, which generates visual futures under prescribed actions; and Plan, which jointly generates action trajectories and their anticipated visual consequences conditioned on an initial image, a language instruction, and an optional visual goal. Our model integrates a compact, structured 3D action representation into a pretrained video diffusion transformer through a mixture-of-transformers architecture with shared base weights, modality-specific adaptation, and bidirectional visual-action attention. Randomized modality visibility lets video and 3D actions serve as either conditioning context or prediction targets across the three modes. Experiments show that unified training improves all three capabilities over single-mode training, including gains in planning quality under a vision-language model evaluation. Through unified training, our model outperforms specialized baselines on 3D hand reconstruction and action-conditioned video prediction across four datasets, while producing goal-directed manipulation videos with stronger instruction adherence and action progression than video-generation baselines. Project Page: https://p3-wam.pages.dev/
