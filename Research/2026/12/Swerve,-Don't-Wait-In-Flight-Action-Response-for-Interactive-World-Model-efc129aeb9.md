---
title: "Swerve, Don't Wait: In-Flight Action Response for Interactive World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40351"
tags: ["Swerve", "世界模型", "去噪惯性"]
---

# Swerve, Don't Wait: In-Flight Action Response for Interactive World Models

揭示去噪惯性并据此提出免训练去噪状态编辑，交互视频世界模型动作响应提前2.61倍。

[阅读原文](https://arxiv.org/abs/2611.40351)

## 内容

arXiv:2611.40351v1 Announce Type: cross
Abstract: Interactive video world models generate video chunk by chunk, causing a critical latency bottleneck: actions arriving mid-generation (in-flight actions) are delayed until the next chunk. Existing training-free updates fail to effectively alter the current chunk's trajectory, while trained correctors lack generalization across different backbones and novel actions. We uncover denoising inertia as the root cause of this failure: in few-step samplers, the first denoising step largely dictates the action trajectory (persistence), while later steps read little of the action (resistance) and mainly add refinement that is largely shared across actions. Guided by this insight, we propose Swerve, a training-free, plug-and-play denoising-state editor for interactive video world models. Swerve rewrites the first step under the new action, partially retains the reusable refinement from completed steps, and reallocates the remaining steps to preserve the original computational budget. A frame mask further enables precise sub-chunk control, seamlessly handling short key presses and multiple rapid actions within a single chunk. Extensive experiments across diverse mainstream backbones demonstrate its broad applicability: Swerve responds $2.61\times$ and $1.87\times$ earlier than the default waiting strategy on minWM and HY-WorldPlay, respectively, achieving near-perfect fidelity to full regeneration (LPIPS of 0.040 and 0.025) with uncompromised visual quality ($-0.03\%$ VBench score). Furthermore, Swerve is orthogonal to existing training-free accelerators, further boosting HY-WorldPlay's response speedup from $1.87\times$ to $2.70\times$.
