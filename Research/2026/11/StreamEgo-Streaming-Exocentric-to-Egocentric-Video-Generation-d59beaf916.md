---
title: "StreamEgo: Streaming Exocentric-to-Egocentric Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26165"
tags: ["StreamEgo", "外视转内视", "流式生成"]
---

# StreamEgo: Streaming Exocentric-to-Egocentric Video Generation

提出StreamEgo实时流式外视转第一视角视频生成框架，单张H100上达24.3 FPS。

[阅读原文](https://arxiv.org/abs/2611.26165)

## 内容

arXiv:2611.26165v1 Announce Type: new
Abstract: Exocentric-to-egocentric (Exo2Ego) video generation transforms third-person recordings into first-person viewpoints, unlocking immersive AR/VR experiences and scalable demonstration synthesis for embodied robotics. Extending it to a streaming setting is expected to further enable live applications. However, existing methods suffer from degraded manipulation regions, overfitting and confinement to fixed-length clips with prohibitive latency. To address these limitations, we present StreamEgo, a real-time framework for unbounded, generalizable Exo2Ego video generation. To resolve intricate manipulation dynamics while supporting the streaming pipeline, a streaming dual-branch prior provides pixel-aligned guidance for translating appearance and skeletal kinematics. We also introduce a region-aware loss curriculum to improve generalization and stabilize multi-objective diffusion training. Furthermore, we distill the model into a chunk-wise autoregressive model, augmented with a region-aware corruption mechanism and a first-chunk curriculum, enabling high-quality, generalizable real-time streaming Exo2Ego generation at 24.3 FPS on a single H100 GPU.
