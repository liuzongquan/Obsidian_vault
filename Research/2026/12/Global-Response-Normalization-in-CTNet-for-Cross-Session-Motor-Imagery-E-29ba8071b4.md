---
title: "Global Response Normalization in CTNet for Cross-Session Motor Imagery EEG"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39636"
tags: ["CTNet", "GRN", "EEG解码"]
---

# Global Response Normalization in CTNet for Cross-Session Motor Imagery EEG

在跨会话运动想象EEG解码中测试全局响应归一化，两个数据集准确率变化均不显著。

[阅读原文](https://arxiv.org/abs/2611.39636)

## 内容

arXiv:2611.39636v1 Announce Type: cross
Abstract: Global response normalization (GRN) adjusts feature gains for each trial. We test this mechanism in cross-session motor imagery EEG decoding with CTNet. Prespecified comparisons pair training across five seeds, and an affine bridge controls for the 32 added parameters. On BCI Competition IV-2a and IV-2b, GRN changed accuracy by $+0.25\pp$ (95\% subject-bootstrap interval $[-0.06,+0.56]\pp$, $p=0.191$) and $-0.02\pp$ ($[-0.21,+0.15]\pp$, $p=0.859$), respectively. IV-2a CTNet accuracy varied from 76.47\% to 81.71\% across three training and validation protocols, while paired GRN estimates ranged from $-0.31$ to $+0.25\pp$. Replacing the trial-dependent response with its training-set mean changed 28 of 12,960 decisions on IV-2a and 13 of 14,200 on IV-2b. An energy-weighted fixed response minimized fitting-set feature error, with more class flips observed on both evaluation sets. Sensor stress tests and a short masked reconstruction pilot yielded no evidence of an accuracy benefit from the adaptive response in the tested settings.
