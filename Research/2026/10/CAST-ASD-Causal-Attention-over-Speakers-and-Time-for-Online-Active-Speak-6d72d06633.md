---
title: "CAST-ASD: Causal Attention over Speakers and Time for Online Active Speaker Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14676"
tags: ["CAST-ASD", "主动说话人检测", "因果注意力"]
---

# CAST-ASD: Causal Attention over Speakers and Time for Online Active Speaker Detection

论文提出CAST-ASD因果联合模型，竞争说话人误报降低32%。

[阅读原文](https://arxiv.org/abs/2610.14676)

## 内容

arXiv:2610.14676v1 Announce Type: new
Abstract: We present CAST-ASD (Causal Attention over Speakers and Time), a causal joint model for active speaker detection (ASD). Recent ASD models improve performance by jointly processing all faces in a scene, but operate offline, with the full clip available before any frame is labelled. Low-latency causal detectors instead process each face independently. CAST-ASD combines joint face reasoning with fully causal inference. It applies scene-level attention across faces within the current frame and causal temporal attention over each face's history, enabling information sharing across speakers with zero lookahead. Its parameter count does not grow with the number of faces. On MSDWild, where most negative face-frames contain a visible competing speaker, CAST-ASD reduces competing-speaker false alarms by 32% relative to the causal per-face detector it extends, with larger gains as scene occupancy increases. It outperforms all causal baselines on both validation splits while using only one-tenth the inter-speaker parameters of a three-block fixed-roster convolution. Code and models are available at https://github.com/prathamg007/CAST-ASD.
