---
title: "A Diagnostic Study of World-Space Human Recovery Under High Camera Dynamics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19729"
tags: ["人体恢复", "相机动态", "K-Pop压力测试"]
---

# A Diagnostic Study of World-Space Human Recovery Under High Camera Dynamics

诊断高相机动态下世界空间人体恢复漂移，提出闭式尺度校正无需重训练。

[阅读原文](https://arxiv.org/abs/2610.19729)

## 内容

arXiv:2610.19729v1 Announce Type: new
Abstract: Monocular world-space human recovery methods excel on current benchmarks, but these rarely include fast camera motion. We introduce the K-Pop stress test, broadcast dance videos that combine fast, large camera motion with dense multi-person choreography. Leading methods produce plausible per-frame meshes on these videos, yet their world-space trajectories drift far from the performers' stage positions. Through a systematic diagnosis, we show that the camera and human estimates each remain self-consistent, and that the drift appears when they are combined at mismatched scales. Each is recovered at its own scale, so a mismatch between the two can turn camera motion into human drift that grows with camera displacement and becomes severe in broadcast dance videos. We derive a closed-form correction that estimates this mismatch and applies one scale to all performers, removing the drift while keeping their relative positions in one shared world frame. It requires no retraining and works with existing backends. Combined with physical constraints, the correction yields stable world-space reconstruction for choreography modeling, scene editing, data generation, and virtual reshooting.
