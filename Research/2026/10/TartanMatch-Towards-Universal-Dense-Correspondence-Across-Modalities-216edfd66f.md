---
title: "TartanMatch: Towards Universal Dense Correspondence Across Modalities"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14513"
tags: ["TartanMatch", "跨模态匹配", "稠密对应"]
---

# TartanMatch: Towards Universal Dense Correspondence Across Modalities

论文提出TartanMatch，统一5种模态25对组合的稠密对应，EPE降61.9%。

[阅读原文](https://arxiv.org/abs/2610.14513)

## 内容

arXiv:2610.14513v1 Announce Type: new
Abstract: Robotic platforms combine multi-modal sensors to operate across diverse conditions, but most dense correspondence methods are limited to RGB-RGB or a small set of modality pairs. Training a model for each modality pair scales poorly with the number of sensors and forgoes potential positive transfer across modality pairs. We introduce TartanMatch, a unified model for dense correspondence across all 25 ordered pairs among RGB, event, thermal, depth, and projected LiDAR. TartanMatch adapts an RGB-pretrained correspondence model to all modality pairs within one shared network using lightweight modality adaptation and a mixture of real and synthetic data. On zero-shot real-world benchmarks, TartanMatch reduces Endpoint Error (EPE) over the strongest baselines by 61.9% for cross-modal matching and 49.6% for same-modal matching. We further show that joint training across all modality pairs improves average matching accuracy over pair-specific training, especially on challenging cross-modal pairs. These results demonstrate that a single model achieves broad multi-modal coverage and state-of-the-art matching accuracy.
