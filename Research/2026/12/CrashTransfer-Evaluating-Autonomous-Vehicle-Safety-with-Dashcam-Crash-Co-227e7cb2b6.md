---
title: "CrashTransfer: Evaluating Autonomous Vehicle Safety with Dashcam Crash-Conditioned World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03058"
tags: ["碰撞转移", "驾驶世界模型", "安全评估"]
---

# CrashTransfer: Evaluating Autonomous Vehicle Safety with Dashcam Crash-Conditioned World Models

提出CrashTransfer框架，利用行车记录仪碰撞视频构建可复用安全关键驾驶场景，闭环评估显示最安全策略仍有20.9%碰撞。

[阅读原文](https://arxiv.org/abs/2612.03058)

## 内容

arXiv:2612.03058v1 Announce Type: cross
Abstract: Assessing the safety of autonomous driving policies requires evaluation in realistic scenarios with exposure to crashes and near-misses that are undesirable to collect at scale with production vehicle fleets. Physics-based simulation offers controlled, repeatable evaluation, but its usefulness depends on realistic models of surrounding-agent behavior. Driving world models can learn such behavior directly from observation data, yet models trained primarily on nominal driving often fail to reliably produce safety-critical interactions. We introduce CrashTransfer, a framework that leverages unstructured dashcam crash footage to construct reusable safety-critical driving scenarios for evaluation in physics-based simulation. Our core contribution is a reference-conditioned video world model that transfers unsafe interactions from naturalistic dashcam footage into counterfactual continuations of initially safe fleet driving scenes. An agentic reconstruction procedure then recovers trajectories from the generated videos and constructs simulator-ready driving logs. Replaying the recovered non-ego trajectories enables closed-loop evaluation of different policies against the same surrounding-agent behavior. In closed-loop log-replay evaluation, we deploy 10 driving policies and reveal that even the safest policies incur collisions in 20.9\% of our generated scenarios. Our results establish a practical route from naturalistic failure videos to reusable scenarios for closed-loop safety benchmarking.
