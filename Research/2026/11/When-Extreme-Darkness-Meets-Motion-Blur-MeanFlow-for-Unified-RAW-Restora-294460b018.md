---
title: "When Extreme Darkness Meets Motion Blur: MeanFlow for Unified RAW Restoration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.01720"
tags: ["MeanFlow", "RAW增强", "极暗光去模糊"]
---

# When Extreme Darkness Meets Motion Blur: MeanFlow for Unified RAW Restoration

发布SIDED数据集并提出RAW tokenizer加MeanFlow单步增强框架，处理极暗光运动模糊。

[阅读原文](https://arxiv.org/abs/2608.01720)

## 内容

arXiv:2608.01720v2 Announce Type: replace-cross
Abstract: Extremely low-light RAW enhancement aims to recover severely attenuated sensor signals, yet existing methods often focus on illumination and noise while overlooking the motion-induced degradations inherent in practical low-light imaging. We present a framework for robust extremely low-light RAW enhancement under realistic acquisition degradations. First, we introduce See in the Degraded Extremely Dark (SIDED), a new dataset that applies controlled motion degradation to extremely low-light RAW pairs while retaining their original sensor noise. Second, we propose a unified RAW tokenizer equipped with explicit domain-conditioned representation calibration to align extremely low-light and well-exposed RAW data, followed by a MeanFlow that performs enhancement in a single function evaluation. To our knowledge, this is the first work to formulate extremely low-light RAW enhancement under realistic motion-degraded acquisition and address it with MeanFlow. We further introduce a physics-guided refinement model to strengthen illumination--reflectance consistency, pixel fidelity, and color preservation without incurring additional inference cost. Extensive experiments demonstrate that our framework achieves state-of-the-art performance in extremely low-light RAW enhancement, and robustly handles coupled motion and noise degradations.
