---
title: "Predicting Sight and Sound for Audio-Visual Perception, World Modeling and Intuitive Physics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37579"
tags: ["JEP-AV", "视听联合感知", "世界模型"]
---

# Predicting Sight and Sound for Audio-Visual Perception, World Modeling and Intuitive Physics

提出JEP-AV联合嵌入预测架构与AVJ-WM世界模型，研究视听联合感知和直觉物理。

[阅读原文](https://arxiv.org/abs/2611.37579)

## 内容

arXiv:2611.37579v1 Announce Type: new
Abstract: Sight and sound provide complementary supervision on a shared time axis. Yet, audio-visual (AV) self-supervised methods commonly encode the two streams separately and align them only per clip, and few benchmarks require integrating them; we address both gaps. We introduce JEP-AV, a joint-embedding predictive architecture whose single transformer encodes video, audio, or both over a shared time axis. It predicts a teacher's assignments to learned prototypes (ProtoLoss) within and across modalities, using token-level and 500 ms chunk-level targets. Building on JEP-AV, we explore world modeling over its representation space: AVJ-WM, an autoregressive world model with modules designed for its features, predicts future AV states and plans through lightweight action adapters, and we compare it with diffusion world models (CDiT) trained on the same features. To evaluate cross-modal integration, we introduce two benchmarks: IntPhys-X, whose intuitive physics tasks can only be solved by combining sight and sound, from matching the two streams to reasoning over sound-action associations in context, and AVNav-Bench, in which the world model itself plans toward image or sound goals. JEP-AV sets the state of the art among frozen self-supervised encoders on audio and AV classification and on sound-prompted segmentation. On AVNav-Bench, AVJ-WM reaches the highest success on distant and sound goals, scoring 39.6% and 19.1% vs. at most 26.9% and 5.1% for diffusion world models. On IntPhys-X, JEP-AV averages 65.5% on the no-context scenarios, ahead of all representation models and on par with Gemini-4 Argon (65.3%). Humans reach 84-99%, whereas the best model in each scenario trails them by over 20 points on average. Cross-modal physical understanding remains an open challenge.
