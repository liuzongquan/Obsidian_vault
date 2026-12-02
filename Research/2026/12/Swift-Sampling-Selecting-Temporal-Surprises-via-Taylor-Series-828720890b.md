---
title: "Swift Sampling: Selecting Temporal Surprises via Taylor Series"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.22678"
tags: ["Swift", "视频采样", "泰勒展开"]
---

# Swift Sampling: Selecting Temporal Surprises via Taylor Series

Swift Sampling用潜空间轨迹的泰勒展开选取时间惊讶帧，额外开销仅0.02倍并提升长视频QA。

[阅读原文](https://arxiv.org/abs/2605.22678)

## 内容

arXiv:2605.22678v2 Announce Type: replace-cross
Abstract: While most frames in long-form video are redundant, the critical information resides in temporal surprises: moments where the actual visual features deviate from their predicted evolution. Inspired by the human brain's predictive coding, we introduce Swift Sampling, an elegant, training-free frame selection algorithm that automatically identifies high-information moments in a video. Specifically, we model a video as a differentiable trajectory in the visual latent space and compute the velocity and acceleration of its features. Then, we apply Taylor expansion to project the expected path of subsequent frames. Frames that diverge sharply from this predicted manifold are identified as temporally surprising frames and selected for sampling. Unlike prior training-free methods that rely on auxiliary networks or video-specific hyperparameter tuning, Swift Sampling is incredibly lightweight, adding only 0.02x additional computational cost over baseline making it 30x cheaper overhead than leading baselines. Across three long-video question answering benchmarks and 10 different downstream tasks, Swift Sampling outperforms uniform sampling and prior query-agnostic baselines. It is especially powerful for long videos with limited frame budgets improving accuracy by up to +12.5 points.
