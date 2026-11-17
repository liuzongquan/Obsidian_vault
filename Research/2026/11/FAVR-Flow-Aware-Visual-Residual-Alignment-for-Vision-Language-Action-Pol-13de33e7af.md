---
title: "FAVR: Flow-Aware Visual Residual Alignment for Vision-Language-Action Policies"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20971"
tags: ["FAVR", "VLA策略", "流感知门控"]
---

# FAVR: Flow-Aware Visual Residual Alignment for Vision-Language-Action Policies

为冻结VLA注入流感知视频特征，RoboTwin 2.0成功率由87.12%升至90.04%。

[阅读原文](https://arxiv.org/abs/2611.20971)

## 内容

arXiv:2611.20971v1 Announce Type: new
Abstract: Pretrained video representations provide rich temporal information for robotic manipulation, yet effectively integrating them into existing vision-language-action (VLA) policies remains challenging. We present Flow-Aware Visual Residual Alignment (FAVR), a lightweight framework for flow-aware visual conditioning of frozen VLA policies. FAVR maintains a compact temporal visual state through linear Test-Time Training (TTT) and retrieves action-conditioned visual features throughout flow-based action generation. By exploiting the affine structure of the frozen action head, we explicitly characterize how injected visual features influence predicted action velocities and formulate flow-aware channel selection as a box-constrained optimization problem. We develop a FISTA-based solver for joint gate optimization and derive an efficient closed-form approximation through diagonalization and rescaling. With only 1.74-2.19M trainable parameters and 5,000 adaptation steps, FAVR improves pretrained VLA policies across benchmarks. On RoboTwin 2.0, FAVR improves LingBot-VLA from 87.12% to 90.04% under clean conditions and from 86.88% to 89.38% under randomized conditions. A controlled ablation on five RoboTwin tasks further shows that flow-aware gating increases average success from 72.0% with a gate shared across flow steps to 82.0%, demonstrating the benefit of adapting visual conditioning throughout action generation.
