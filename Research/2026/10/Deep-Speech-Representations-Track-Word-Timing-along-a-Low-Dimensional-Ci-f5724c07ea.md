---
title: "Deep Speech Representations Track Word Timing along a Low-Dimensional Circular Trajectory"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16273"
tags: ["语音表征", "词时序", "循环轨迹"]
---

# Deep Speech Representations Track Word Timing along a Low-Dimensional Circular Trajectory

发现词时序在深度语音表征中呈低维近圆轨迹，据此提出RoSeg词分割方法。

[阅读原文](https://arxiv.org/abs/2610.16273)

## 内容

arXiv:2610.16273v1 Announce Type: new
Abstract: Speech timing is fundamental for speech models to recognize words accurately, but how word-timing information is represented in speech models remains underexplored. We study this question using the framework of representational geometry, which investigates whether and how concepts are represented in low-dimensional subspaces of the representation space. Prior work in cognitive neuroscience has shown that when HuBERT feature sequences are averaged across words of the same duration, they form near-circular trajectories from word onset to word offset in a two-dimensional "temporal subspace." Here we show that this circular structure of word timing is a general property of deep speech representations, by demonstrating its emergence in nine additional speech models covering both supervised and self-supervised. We then move beyond averaged word segments and show that in HuBERT, the circular trajectories are consistent enough at the level of individual words to perform word segmentation. Our approach, Rotary Segmentation (RoSeg), achieves 64.3% boundary F-score on Librispeech by detecting word boundaries when cycles complete in the temporal subspace. Although supervision is needed to identify a good subspace, nevertheless this result demonstrates much stronger implicit word knowledge in HuBERT than has previously been shown.
