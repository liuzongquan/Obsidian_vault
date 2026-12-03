---
title: "From Scores to Samples: Elastic Forcing for Autoregressive Video Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.35491"
tags: ["Elastic Forcing", "视频生成", "MMD"]
---

# From Scores to Samples: Elastic Forcing for Autoregressive Video Generation

提出Elastic Forcing用冻结表示空间的MMD直接学习 rollout 分布，1.3B模型VBench总分提升且保持17FPS。

[阅读原文](https://arxiv.org/abs/2609.35491)

## 内容

arXiv:2609.35491v4 Announce Type: replace-cross
Abstract: Few-step autoregressive video generation commonly relies on Distribution Matching Distillation (DMD), which requires a bidirectional diffusion teacher and an auxiliary fake-score model. We introduce \textbf{Elastic Forcing}, which learns the rollout distribution directly from reference videos by minimizing maximum mean discrepancy (MMD) in frozen representation spaces. To capture both spatial appearance and temporal dynamics, we match distributions in complementary frozen image and self-supervised video representation spaces. To make this matching efficient, estimation--differentiation decoupling uses a larger rollout population to estimate MMD and a smaller subset to update the generator. With the same architecture and initialization as Self Forcing, our 1.3B model improves VBench Total from 83.95 to 84.25 while retaining 17 FPS inference. Removing auxiliary score models also enables 14B post-training on eight H200 GPUs. Human evaluation favors our models over Self-Forcing at 1.3B and Self-Forcing 14B (Krea Realtime). Combining teacher-forcing initialization with real-video references further enables autoregressive adaptation without teacher-generated trajectories or references.
