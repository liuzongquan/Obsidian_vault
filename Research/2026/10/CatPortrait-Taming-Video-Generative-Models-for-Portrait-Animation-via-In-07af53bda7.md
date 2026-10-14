---
title: "CatPortrait: Taming Video Generative Models for Portrait Animation via In-context Conditioning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14957"
tags: ["CatPortrait", "人像动画", "上下文条件"]
---

# CatPortrait: Taming Video Generative Models for Portrait Animation via In-context Conditioning

论文提出CatPortrait，用3D人脸引导的上下文条件实现可控人像动画。

[阅读原文](https://arxiv.org/abs/2610.14957)

## 内容

arXiv:2610.14957v1 Announce Type: new
Abstract: Recent video generative models have shown strong capability in synthesizing high-quality and temporally coherent videos. Yet, adapting them for controllable portrait animation remains nontrivial, as existing methods typically rely on architectural changes or extra conditioning modules, increasing complexity and reducing compatibility with pretrained models. We present CatPortrait, a simple and effective framework that enables controllable portrait animation via 3D face guidance as in-context conditioning. CatPortrait preserves the original video generation backbone and injects structured 3D facial guidance into the input space through spatial concatenation, allowing pretrained image-to-video models to animate portraits without sacrificing their pretrained priors. CatPortrait supports both video-driven and audio-driven portrait animation within a unified framework. Extensive experiments demonstrate that CatPortrait achieves competitive or superior results across both settings.
