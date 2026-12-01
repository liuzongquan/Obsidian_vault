---
title: "Blur2Dynamics: Adapting Video Encoders to Infer Latent-Video Features from a Single Blurred Image"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41561"
tags: ["Blur2Dyn", "去模糊", "V-JEPA"]
---

# Blur2Dynamics: Adapting Video Encoders to Infer Latent-Video Features from a Single Blurred Image

提出Blur2Dynamics，用V-JEPA特征从单张模糊图推断潜在视频动态并重建清晰视频。

[阅读原文](https://arxiv.org/abs/2611.41561)

## 内容

arXiv:2611.41561v1 Announce Type: new
Abstract: Blur-to-video generation is a challenging inverse problem where the goal is to take a single blurred image and generate the underlying clean video. However, since motion blur is the result of temporal integration and there are infinitely many pathways that can lead to the same blurred image, the problem is intrinsically ill-posed, and many existing methods either produce incorrect dynamics or require dense motion trajectories as side information. In this paper, we address the problem by deriving the underlying probabilistic graphical model and a set of approximations that lead to a practical implementation. The proposed method, Blur2Dynamics, uses a pretrained V-JEPA encoder to predict the features that a frozen V-JEPA teacher extracts from the sharp video that produced the blur, and a conditional video generator to reconstruct the sharp video from the blur and these features. Because these features carry motion information the renderer follows, user-drawn arrows (arrow cues) resolve the ambiguous temporal ordering. Without cues, Blur2Dynamics has the lowest optical-flow error, scored up to time reversal, of tested methods on most held-out benchmarks, with competitive fidelity. With simulated cues, cued objects follow in 95.8% of synthetic multi-object commands and 58 of 60 commands on real clips.
