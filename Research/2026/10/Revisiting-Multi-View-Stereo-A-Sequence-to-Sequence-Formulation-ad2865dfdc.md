---
title: "Revisiting Multi-View Stereo: A Sequence-to-Sequence Formulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.24850"
tags: ["多视图立体", "序列到序列", "全局代价体积"]
---

# Revisiting Multi-View Stereo: A Sequence-to-Sequence Formulation

将已知相机参数的多视图立体表述为序列到序列任务，联合预测所有输入视图的几何。

[阅读原文](https://arxiv.org/abs/2609.24850)

## 内容

arXiv:2609.24850v2 Announce Type: replace
Abstract: Computing accurate geometry from multi-view images is a fundamental problem in computer vision. Recent feed-forward (FF) models jointly estimate 3D geometry and camera parameters, but they typically suffer from geometry distortion caused by reconstruction ambiguity, even when ground-truth camera parameters are supplied. In this paper, we study the multi-view stereo (MVS) problem with known camera parameters and propose a novel approach that bridges conventional MVS and FF methods. Rather than casting MVS as a sequence-to-one mapping that predicts depth only for a single reference view, we reformulate it as a sequence-to-sequence task, akin to FF models, that jointly predicts geometry for all input views. We introduce a global transformer-based architecture with two components that explicitly exploit camera-induced priors: ray-map embeddings that inject camera parameters into image patch tokens, making the transformer camera-aware, and a unified global cost volume that replaces conventional per-view cost volumes to jointly capture 3D structure across all views. Extensive experiments on multiple public benchmarks show our approach achieves state-of-the-art performance, surpassing both MVS and FF reconstruction baselines.
