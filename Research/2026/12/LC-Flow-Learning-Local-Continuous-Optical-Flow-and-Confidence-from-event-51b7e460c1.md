---
title: "LC-Flow: Learning Local Continuous Optical Flow and Confidence from events"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.24604"
tags: ["LC-Flow", "事件相机", "光流估计"]
---

# LC-Flow: Learning Local Continuous Optical Flow and Confidence from events

提出局部循环框架LC-Flow增量处理事件流并维护区域隐状态，联合估计光流与置信度，仅在单条户外序列训练即在MVSEC（含未见室内场景）达最优。

[阅读原文](https://arxiv.org/abs/2605.24604)

## 内容

arXiv:2605.24604v2 Announce Type: replace
Abstract: Event cameras capture brightness changes with microsecond resolution, yet existing optical flow methods fail to fully exploit this temporal detail. Frame-based approaches accumulate events over a fixed window long enough to be densely populated, then regress a global flow field; they are accurate but tie their output to this training-time window and overfit to global scene priors that transfer poorly across domains, while model-based local methods operate statelessly, discarding temporal history between predictions and yielding inaccurate flows. We propose LC-Flow, a local recurrent framework that incrementally processes event streams while maintaining independent hidden states for spatially localized regions. Unlike fixed-window processing, the persistent recurrent states accumulate temporal information across inference intervals, enabling flow estimation at arbitrary query timestamps. To address local motion ambiguity, LC-Flow jointly estimates flow and confidence, which enables filtering unreliable predictions and guides multi-scale aggregation into a dense flow field. By avoiding globally aggregated scene features, LC-Flow reduces reliance on scene-specific spatial priors. Trained on a single outdoor sequence, LC-Flow achieves state-of-the-art performance on MVSEC, including unseen indoor scenes, while additional zero-shot experiments on DSEC demonstrate the transferability of flow structure under scale-aligned evaluation.
