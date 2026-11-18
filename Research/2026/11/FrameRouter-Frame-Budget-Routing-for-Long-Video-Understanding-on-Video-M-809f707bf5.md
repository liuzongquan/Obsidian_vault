---
title: "FrameRouter: Frame Budget Routing for Long-Video Understanding on Video-MME-v2 and Beyond"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23055"
tags: ["FrameRouter", "长视频理解", "帧预算"]
---

# FrameRouter: Frame Budget Routing for Long-Video Understanding on Video-MME-v2 and Beyond

提出免训练帧预算路由框架，在相同平均视觉预算下按问题分配抽帧，提升长视频问答。

[阅读原文](https://arxiv.org/abs/2611.23055)

## 内容

arXiv:2611.23055v1 Announce Type: new
Abstract: Long-video question answering benchmarks like Video-MME-v2 typically evaluate systems under a uniform frame budget for every question, despite stark variation in the evidence each query actually demands. We analyze this mismatch on Video-MME-v2 and find that different question subsets prefer different frozen frame-budget policies, while uniformly increasing the frame count does not reliably improve all metrics. These findings motivate fixed-mean frame-budget routing, a controlled inference setting in which each question may receive a different frame budget while the average budget matches a uniform reference. We introduce FrameRouter, a training-free test-time framework that combines an evidence-demand router, a budget-constrained allocation rule, and a frozen bank of frame-sampling policies. By controlling how much visual evidence each question receives while leaving the underlying samplers unchanged, FrameRouter is orthogonal to query-aware frame selection. Across Video-MME-v2 and several long-video understanding benchmarks, FrameRouter improves long-video question answering by using the same average visual budget more selectively across questions. Code is available at https://github.com/bingjunluo/FrameRouter.
