---
title: "Unified Physical-Digital Face Security across Lossy Channels"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05590"
tags: ["NOVA", "人脸安全", "损失信道"]
---

# Unified Physical-Digital Face Security across Lossy Channels

提出NOVA统一物理-数字人脸安全框架，跨11基准与10种信道提升检测鲁棒性。

[阅读原文](https://arxiv.org/abs/2612.05590)

## 内容

arXiv:2612.05590v1 Announce Type: new
Abstract: Practical facial authentication requires a single unified detector that generalizes across digital manipulations and physical presentation attacks while surviving lossy transmission channels. However, naive unification exposes two structural bottlenecks: (1) cross-task evidence suppression in joint training, where missing physical spoofing textures on digital or diffusion forgeries cause the physical branch to output negative residuals that cancel positive forgery evidence; and (2) asymmetric probe sensitivity under lossy channels, where low-pass compression probes (e.g., JPEG) benefit physical anti-spoofing via denoising but harm clean deepfake detection by erasing subtle synthesis traces, while learned view-fusion gates fail due to strong collinearity between backbone features and the primary classification logit. To resolve both bottlenecks without test-time priors, we propose NOVA (Non-negative Orthogonal View-Adaptive framework) for unified physical-digital face security across lossy channels. First, Cross-Task Evidence Aggregation aligns task-specific heads using shared genuine references from both sources to suppress cross-task false positives. We retain positive physical residuals and bound negative digital residuals, preventing missing physical cues from suppressing digital forgery evidence. Second, Score-Orthogonal View Routing projects backbone features onto the subspace orthogonal to the primary logit via Singular Value Decomposition (SVD). Free from initial prediction bias, lightweight observers reliably sense channel degradations and task distributions. This allows the router to adaptively assign noisy or physical inputs to a debiased compression probe, while preserving clean digital inputs with a horizontal flip. Extensive evaluations across 11 benchmarks, 10 channel conditions, and multiple vision backbones validate the effectiveness of NOVA.
