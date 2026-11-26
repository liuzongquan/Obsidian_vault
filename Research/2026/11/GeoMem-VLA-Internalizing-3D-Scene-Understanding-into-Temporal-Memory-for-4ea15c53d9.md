---
title: "GeoMem-VLA: Internalizing 3D Scene Understanding into Temporal Memory for Vision-Language-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.29866"
tags: ["GeoMem-VLA", "3D场景记忆", "LIBERO"]
---

# GeoMem-VLA: Internalizing 3D Scene Understanding into Temporal Memory for Vision-Language-Action Models

论文提出GeoMem-VLA将3D场景与运动监督内化为潜在token与时序记忆，LIBERO成功率98.9%，真实任务78.0%。

[阅读原文](https://arxiv.org/abs/2610.29866)

## 内容

arXiv:2610.29866v3 Announce Type: replace
Abstract: Vision-Language-Action (VLA) models typically predict actions from current 2D observations, whereas existing 3D policies infer geometry per step without retaining it across an episode. Action generation under occlusion and across multiple stages requires a compact spatial abstraction that persists over time without reconstructing a full 3D scene at each step. Based on this insight, we introduce GeoMem-VLA, a framework that internalizes explicit 3D scene and motion supervision into learnable latent GeoPlantokens, leaving the vision-language backbone's native visual embeddings unaligned. During training, a frozen geometry teacher and demonstration trajectories supervise these tokens via an auxiliary flow-matching head over current scene point maps and future end-effector tracks. Across steps, the policy stores observation and GeoPlan representations in separate memory banks, merges similar adjacent states into event memories, and fuses retrieved history with current features to predict actions. At inference, the 3D teacher and auxiliary head are removed, and action generation relies solely on the latent GeoPlan tokens and episode memory without explicit scene reconstruction. GeoMem-VLA achieves average success rates of 98.9% on LIBERO, 91.10% and 91.24% on RoboTwin 2.0 Clean and Randomized settings, and 78.0% across five real-world manipulation tasks.
