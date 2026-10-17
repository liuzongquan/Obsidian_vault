---
title: "SonicWorld: Source-Centric Latent Dynamics for Spatial Audio Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17131"
tags: ["SonicWorld", "空间音频", "Sonic-Bench"]
---

# SonicWorld: Source-Centric Latent Dynamics for Spatial Audio Reasoning

发布Sonic-Bench并提出来源中心潜动态模型SonicWorld，提升空间音频定位与运动推理。

[阅读原文](https://arxiv.org/abs/2610.17131)

## 内容

arXiv:2610.17131v3 Announce Type: replace-cross
Abstract: Dynamic spatial audio reasoning requires a model to associate changing acoustic observations with the correct source and recover its spatial state at a queried time or interval, a challenge intensified by overlapping speech and source motion. To study this problem, we introduce Sonic-Bench, comprising 2.8K first-order Ambisonics clips and 28.8K target-specific question-answer pairs across 480 simulated indoor scenes. The benchmark covers localization, distance estimation, and motion reasoning in single- and dual-source settings. We further propose SonicWorld, which integrates physical, learned acoustic, and semantic features into persistent source states through learned transitions and recurrent updates, and projects them into an Omni LLM for spatial reasoning. Compared with Spatial-Omni on the Sonic-Bench test split, SonicWorld improves direction accuracy from 31.98% to 34.69% and reduces azimuth error from 57.22{\deg} to 48.01{\deg}. In zero-shot transfer to Spatial LibriSpeech, SonicWorld retains strong localization performance, achieving 73.98% direction accuracy and 19.29{\deg} azimuth error, compared with 27.14% and 70.74{\deg} for Spatial-Omni.
