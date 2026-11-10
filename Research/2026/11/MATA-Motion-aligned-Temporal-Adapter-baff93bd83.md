---
title: "MATA: Motion-aligned Temporal Adapter"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10004"
tags: ["MATA", "视频动作识别", "参数高效"]
---

# MATA: Motion-aligned Temporal Adapter

提出MATA在冻结CLIP上用时序相位对齐和深度可分离卷积运动转移算子进行参数高效适配，仅约360万参数在细粒度视频动作基准上达SOTA。

[阅读原文](https://arxiv.org/abs/2611.10004)

## 内容

arXiv:2611.10004v1 Announce Type: new
Abstract: Few-shot fine-grained video action recognition requires recognizing novel action classes from only a few labeled examples. The difficulty is that visually similar actions often share actors, scenes, poses, and objects, differing only in the order, timing, and short duration of motion changes. We study this problem under three practical constraints: few tunable parameters, low compute cost, and use of the video modality alone. We propose Motion-aligned Temporal Adapter (MATA), a parameter-efficient adapter on top of a frozen CLIP backbone. MATA specializes CLIP features along the temporal dimension using two components: temporal phase alignment through learnable temporal positional embeddings, and a local motion transition operator through depth-wise convolution. With only ~3.6M tunable parameters, MATA achieves state-of-the-art performance across multiple fine-grained benchmarks while remaining robust to both visual corruptions and temporal disruptions induced by frame dropping. Code is available at https://github.com/prakashchhipa/MATA-Motion-aligned-Temporal-Adapter
