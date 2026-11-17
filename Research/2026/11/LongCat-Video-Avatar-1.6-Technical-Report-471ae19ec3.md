---
title: "LongCat-Video-Avatar 1.6 Technical Report"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18822"
tags: ["LongCat-Video-Avatar", "音频驱动数字人", "10分钟视频"]
---

# LongCat-Video-Avatar 1.6 Technical Report

发布LongCat-Video-Avatar 1.6技术报告，用强化学习与策略内蒸馏改进后训练，可生成长度超10分钟的数字人视频。

[阅读原文](https://arxiv.org/abs/2611.18822)

## 内容

arXiv:2611.18822v1 Announce Type: new
Abstract: Recent advances in audio-driven avatar video generation have enabled increasingly realistic synthesis, yet achieving precise lip-audio synchronization, natural, human-like motion, and visual consistency over long sequences remains challenging. We present LongCat-Video-Avatar 1.6, which builds on LongCat-Video-Avatar 1.5 to improve expressive naturalness and reduce error accumulation during extended generation, e.g., exaggerated lip movements and overly red, temporally unstable lip coloration, enhance the naturalness of facial expressions and coordinated head and body movements. These improvements are driven by a refined post-training pipeline that integrates reinforcement learning, improved classifier-free guidance strategies for DMD-based few-step distillation, long-video rollouts, and on-policy distillation. Together, these refinements improve expressive realism and enable the generation of videos exceeding 10 minutes while maintaining visual quality and temporal consistency. Arena evaluations show that LongCat-Video-Avatar 1.6 outperforms its predecessor and competing commercial audio-driven avatar models, demonstrating the effectiveness of the improved post-training pipeline.
