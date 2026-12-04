---
title: "Punctum: Selective Token Extraction and Evidence Adaptation for AI-Generated Video Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05684"
tags: ["Punctum", "AI视频检测", "token选择"]
---

# Punctum: Selective Token Extraction and Evidence Adaptation for AI-Generated Video Detection

提出Punctum时空token选择与证据适配，仅用1.4% token即超越全token读出。

[阅读原文](https://arxiv.org/abs/2612.05684)

## 内容

arXiv:2612.05684v1 Announce Type: new
Abstract: AI generated video detection aims to distinguish synthetic content from real videos. Dense readout aggregates features from pretrained visual encoders into video level representations. However, processing the full token grid mixes subtle temporal cues with redundant scene content, increasing downstream costs and diluting discriminative evidence. To address these challenges, we introduce Punctum, a framework that integrates with a range of pretrained image and video backbones to select the most informative subset of tokens and adapt contextual features for video detection. To identify these tokens while accounting for spatial displacement, we design a spatiotemporal token selection module that prioritizes locations with large residuals after local feature matching across adjacent time slices. To strengthen the temporal cues at these locations, we develop a context-guided evidence adaptation module that refines selected features and uses global video context to guide their fusion across encoder layers. From these fused features, we learn a video representation using labeled source videos and apply real reference scoring in the resulting feature space, treating local deviations from real training representations as evidence of generation. Experiments show that Punctum requires only 1.4% of tokens for downstream readout to outperform readout using all tokens and uniform sampling with the same token budget, while consistently improving detection across multiple pretrained visual encoders.
