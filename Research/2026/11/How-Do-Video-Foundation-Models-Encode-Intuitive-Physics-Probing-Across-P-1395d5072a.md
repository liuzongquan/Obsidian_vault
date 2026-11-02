---
title: "How Do Video Foundation Models Encode Intuitive Physics? Probing Across Pretraining Paradigms"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.09646"
tags: ["V-JEPA", "VideoMAE", "直觉物理"]
---

# How Do Video Foundation Models Encode Intuitive Physics? Probing Across Pretraining Paradigms

用冻结特征探针比较V-JEPA、VideoMAE与LTX-Video，发现视频基础模型可解码直觉物理，但依赖基准与读出方式。

[阅读原文](https://arxiv.org/abs/2606.09646)

## 内容

arXiv:2606.09646v3 Announce Type: replace-cross
Abstract: Do video foundation models encode a usable sense of how the physical world works, and does intuitive physics emerge naturally from large-scale video pretraining? In this work, we study whether pretrained video foundation models encode intuitive-physics information in their frozen representations, and how its accessibility varies across pretraining paradigms, layers, backbone variants, and probe types. Using frozen-feature probing on IntPhys2 and Minimal Video Pairs (MVP), we compare predictive joint-embedding models (V-JEPA), masked reconstruction models (VideoMAE), and diffusion-based video generators (LTX-Video). We find that across linear, MLP, and temporal attentive probes, physics-relevant information is generally weakest in early layers and most accessible at intermediate to late depth. On MVP, temporal attentive probes substantially outperform linear readouts, with V-JEPA achieving 95.0% pair consistency. On IntPhys2, linear probes recover more signal, and VideoMAE attains the strongest temporal attentive result at 73.9% violation-of-expectation accuracy. On both benchmarks, attentive probe performance on LTX consistently underperforms compared to the other two pretraining paradigms. Together, these results suggest that intuitive-physics is broadly decodable from video foundation models, but it is not represented as a single, uniform capability. Its accessibility, and especially its temporal grounding, depends much more on the benchmark and readout than on a simple hierarchy of pretraining objectives or model scale.
