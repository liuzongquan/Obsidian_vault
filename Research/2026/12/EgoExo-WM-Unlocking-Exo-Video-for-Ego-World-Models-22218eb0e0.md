---
title: "EgoExo-WM: Unlocking Exo Video for Ego World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.15477"
tags: ["EgoExo-WM", "世界模型", "外中心视频"]
---

# EgoExo-WM: Unlocking Exo Video for Ego World Models

提出从外中心视频提取身体姿态并转换为自我中心视频，用于训练全身动作条件自我中心世界模型，提升预测质量和下游规划。

[阅读原文](https://arxiv.org/abs/2605.15477)

## 内容

arXiv:2605.15477v3 Announce Type: replace
Abstract: Egocentric world models present a promising direction for enabling agents to predict and plan, but their performance is constrained by the limited availability of egocentric data and its inherent partial observability of humans' physical actions. In contrast, exocentric video is abundant and reveals body poses well, but lacks direct alignment with an agent's action space---and is not egocentric. We propose a method to bridge this gap by extracting structured body pose from exocentric video as a representation of action and transforming the exocentric video to egocentric video, informed by 3D human motion. This process unlocks the integration of in-the-wild exocentric data for egocentric world model training. We show that training whole-body action-conditioned egocentric world models with our converted data significantly improves both prediction quality and downstream planning performance, where we infer the sequence of body poses needed to achieve a visual goal state. Our approach paves the way to enlist arbitrary in-the-wild videos for building powerful egocentric world models, furthering applications in robot planning and augmented-reality guidance.
