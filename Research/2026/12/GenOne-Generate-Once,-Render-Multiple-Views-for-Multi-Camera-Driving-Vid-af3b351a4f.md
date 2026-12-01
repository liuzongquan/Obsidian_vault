---
title: "GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41524"
tags: ["GenOne", "多相机视频", "场景Token"]
---

# GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation

提出GenOne，用统一全局场景Token表示多相机视频，生成一次渲染多视角，降低冗余。

[阅读原文](https://arxiv.org/abs/2611.41524)

## 内容

arXiv:2611.41524v1 Announce Type: new
Abstract: Multi-camera video generation is essential for driving world models. However, existing methods typically generate a separate video representation for each camera, repeatedly synthesizing overlapping scene content while requiring additional mechanisms to maintain cross-view consistency, which introduces substantial redundancy and computational overhead. We present GenOne, a \textit{generate once, render multiple views} framework that replaces separate camera-specific video representations with a compact, unified global scene-token representation. By representing shared scene content only once, GenOne greatly reduces the number of tokens required for generation, decoupling the generative cost from the number of output cameras. To achieve this, we develop a scene tokenizer that consolidates multi-camera videos into shared scene tokens, which can be decoded into multiview videos. We further train a flow-matching model to generate these global scene tokens for efficient multiview video generation. Experiments demonstrate that GenOne substantially accelerates multi-view video generation with competitive visual quality.
