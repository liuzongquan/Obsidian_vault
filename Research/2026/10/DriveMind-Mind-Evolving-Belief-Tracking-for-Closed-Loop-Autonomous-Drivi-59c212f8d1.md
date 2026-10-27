---
title: "DriveMind: Mind-Evolving Belief Tracking for Closed-Loop Autonomous Driving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32069"
tags: ["DriveMind", "信念跟踪", "自动驾驶"]
---

# DriveMind: Mind-Evolving Belief Tracking for Closed-Loop Autonomous Driving

论文提出 DriveMind，用类粒子滤波的信念跟踪并行保留多个场景假设，Bench2Drive 驾驶得分从 68.50 提升至 81.37。

[阅读原文](https://arxiv.org/abs/2610.32069)

## 内容

arXiv:2610.32069v1 Announce Type: new
Abstract: Recent multimodal large language models (MLLMs) can perceive a traffic scene, reason about it, and propose a driving action within a single model. However, existing MLLM-based drivers reason from scratch at each frame and commit to a single explanation, discarding earlier hypotheses about the scene. When the scene is ambiguous, the agent locks in on the wrong interpretation and acts on it before evidence accumulates. In this paper, we propose DriveMind, an MLLM-based driving framework that keeps several hypotheses about the scene alive at the same time and updates their weights as new frames arrive. Inspired by particle filtering, DriveMind propagates each hypothesis through a VLM, scores it against the current observation, and resamples to maintain diversity. On Bench2Drive, adding belief tracking to the same driving pipeline improves the Driving Score (DS) from 68.50 to 81.37 and the Success Rate (SR) from 41.36% to 54.09%. The largest gains occur on ambiguous scenarios such as unsignalized intersections (+20.0 DS) and oncoming-traffic interactions (+20.5 DS). Beyond the overall metrics, DriveMind also improves fine-grained interactive driving abilities such as merging, emergency braking, and give-way.
