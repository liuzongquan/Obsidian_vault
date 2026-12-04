---
title: "GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04926"
tags: ["GRIPWorld", "机器人世界模型", "几何引导"]
---

# GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance

提出交互感知机器人世界模型GRIPWorld，用动作条件深度分支单次前向提供几何引导并加强交互区域监督，提升预测视频保真度并用于策略评估与增强。

[阅读原文](https://arxiv.org/abs/2612.04926)

## 内容

arXiv:2612.04926v1 Announce Type: cross
Abstract: Action-conditioned world models offer a promising route to simulating robot interactions for policy evaluation and learning. However, RGB-centric prediction learns spatial structure implicitly, while explicit geometry generation introduces additional denoising, and scene-wide objectives do not explicitly prioritize manipulation-critical regions. To address these challenges, we propose GRIPWorld, an interaction-aware robot world model with single-pass geometric guidance. An action-conditioned depth-prediction branch learns future scene structure and provides intermediate features in a single forward pass per prediction window, guiding RGB denoising without sampling a complete future-depth sequence. Targeted interaction-region supervision further shapes these conditioning features to retain manipulation-relevant local information. Experiments demonstrate improved visual fidelity, spatial consistency, and local interaction quality in predicted robot videos. Real-world experiments further demonstrate the model's utility for policy evaluation and policy improvement through synthetic data augmentation.
