---
title: "SPIRAL-360: Stratified Panoramic Instruction Replay and Angular Learning for Visual Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.02479"
tags: ["SPIRAL-360", "全景视觉定位", "球面注意力"]
---

# SPIRAL-360: Stratified Panoramic Instruction Replay and Angular Learning for Visual Grounding

提出几何感知的全景视觉定位框架，分层重放与球面方向正则提升定位。

[阅读原文](https://arxiv.org/abs/2607.02479)

## 内容

arXiv:2607.02479v2 Announce Type: replace
Abstract: Localizing targets in $360^\circ$ environments requires combining global context with fine-grained evidence despite projection distortion and horizontal wrap-around. Uneven directional coverage compounds these challenges, particularly for seam-adjacent and polar targets. We present SPIRAL-360, a geometry-aware framework with separately trained single-turn and multi-turn models for panoramic localization. Spherically Stratified Replay (SSR) broadens directional coverage through stratified sampling and consistent transformations of panoramas, target annotations, and tool trajectories. TapSphere incorporates spherical distance priors into panoramic visual attention, while Spherical Direction Regularization (SDR) complements coordinate-token prediction with auxiliary direction supervision during training. The single-turn model predicts directly from the panorama, while the multi-turn model inspects tool-generated perspective views. We construct SPIRAL-360 Search, a curated dataset of trajectories interleaving reasoning, projection actions, and visual observations. Both models undergo full-parameter supervised fine-tuning followed by policy optimization. Experiments demonstrate state-of-the-art localization on S360 and competitive cross-dataset transfer, including H$^\*$Bench. Systematic ablations support the effectiveness of this geometric learning design.
