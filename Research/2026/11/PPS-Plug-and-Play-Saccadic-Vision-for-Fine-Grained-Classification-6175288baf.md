---
title: "PPS: Plug-and-Play Saccadic Vision for Fine-Grained Classification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.15688"
tags: ["PPS", "扫视视觉", "细粒度分类"]
---

# PPS: Plug-and-Play Saccadic Vision for Fine-Grained Classification

PPS受人类扫视启发，为预训练骨干加优先级头与交叉注意力融合块，以线性复杂度提升九项细粒度分类基准。

[阅读原文](https://arxiv.org/abs/2509.15688)

## 内容

arXiv:2509.15688v2 Announce Type: replace-cross
Abstract: Fine-grained visual classification benefits from high-resolution inputs to resolve subtle, localized cues, but at the cost of large compute and memory budgets. Inspired by human saccadic vision, we propose a lightweight extension that turns any pretrained backbone with spatial feature maps into a saccadic classifier through glimpse-induced inference. The only architectural additions are a small priority head and a single cross-attention fusion block. The same weight-tied encoder encodes a downsampled peripheral glance, exposes the spatial feature map from which the priority head predicts a glimpse-priority distribution and re-encodes high-resolution glimpse crops sampled from that distribution in parallel. A sequential sampler with non-maximum suppression draws a runtime-configurable number of glimpses. A residual multi-head cross-attention block then fuses the glance against the glimpses. To improve the quality of the priority maps, we train the priority head by a per-glimpse information-gain target from a lightweight per-image memory bank. This requires no reinforcement learning. Complexity is linear in the number of glimpses and peak memory is decoupled from input resolution. Across nine benchmarks our framework improves consistently over its backbones.
